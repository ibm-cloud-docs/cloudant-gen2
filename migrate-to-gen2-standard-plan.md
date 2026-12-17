---
copyright:
  years: 2026, 2026
lastupdated: "2026-12-17"

keywords: cloudant standard migration, gen1 to gen2, classic infrastructure, vpc, replication, private endpoints, iam authentication

subcollection: cloudant-gen2

---

{{site.data.keyword.attribute-definition-list}}

# Migrating {{site.data.keyword.cloudant_short_notm}} Standard from Gen 1 to Gen 2
{: #migrating-cloudant}

[Gen 2]{: tag-purple}

Migrate your {{site.data.keyword.cloudant_short_notm}} Standard deployment from Gen 1 to Gen 2 by using continuous replication. Create a target instance, replicate, and switch over.
{: shortdesc}

Use this tutorial to migrate your {{site.data.keyword.cloudant_short_notm}} Standard deployment from Gen 1 (Classic) to Gen 2 (VPC) without using the Migration hub.

{{site.data.keyword.cloudant_short_notm}} uses continuous replication as its migration path. Because the source keeps running and replication runs in the background, this approach does not require a maintenance window or planned downtime. When you are satisfied that the target is in sync, you switch your applications over at a time of your choosing.

Migration from Gen 1 to Gen 2 changes the URL and credentials your application uses to connect to {{site.data.keyword.cloudant_short_notm}}. It is not possible to retain your original URL.
{: important}

## Key considerations before you begin
{: #key-considerations}

Review these requirements before you start the migration.

### Authentication requirement
{: #auth-requirement}

Gen 2 {{site.data.keyword.cloudant_short_notm}} supports IAM authentication only. Legacy credentials (username and password) are not available on Gen 2. Your application must be able to authenticate using IBM IAM API keys. The official {{site.data.keyword.cloudant_short_notm}} SDKs support IAM authentication. If you are using a custom HTTP client, confirm that it supports IBM IAM authentication before you begin.

### Search compatibility
{: #search-compatibility}

Gen 2 Search has the same API as on Gen 1, but Gen 2 uses a newer version of Apache Lucene.

It is very important that data that is indexed using {{site.data.keyword.cloudant_short_notm}} Search is the same data type for the same indexed field name, from document to document. That is, if the `timestamp` field is a _number_ field, then only _number_ values must be indexed for the `timestamp` field - attempting to mix numbers with other data types will cause problems.

It is worthwhile checking the types of each field that is intended to be indexed in a database. A MapReduce view can be created to show the range of data types:

```javascript
function(doc) {
  const fields = ["first_name", "last_name", "joined_date"];
  for (var i in fields) {
    const field = fields[i];
    emit([field, typeof(doc[field])]);
  }
}
```
{: codeblock}

Using a `_count` reducer and querying the resultant view with `?group=true`, we might see:

```json
{
  "rows": [
    {"key": ["first_name", "string"], "value": 3},
    {"key": ["joined_date", "number"], "value": 1},
    {"key": ["joined_date", "string"], "value": 2},
    {"key": ["last_name", "string"], "value": 3}
  ]
}
```
{: codeblock}

Notice that `joined_date` is using a mix of data types. Fix source data before migrating to Gen 2.

In the search index function itself, it's always worth checking that the field is of the correct type at index-time:

```javascript
function(doc) {
  if (typeof(doc.first_name) === 'string') {
    index('first_name', doc.first_name, { store: true });
  }
  if (typeof(doc.last_name) === 'string') {
    index('last_name', doc.last_name, { store: true });
  }
  if (typeof(doc.joined_date) === 'number') {
    index('joined_date', doc.joined_date, { store: true });
  }
}
```
{: codeblock}

### Search faceting
{: #search-faceting}

The faceting feature of {{site.data.keyword.cloudant_short_notm}} Search returns counts of documents that share the same indexed value. On Gen 1, these counts are floating-point numbers. On Gen 2, they are integers. For example, Gen 1 returns `2.0`, and Gen 2 returns `2`.

If your application uses the `counts` query parameter, check that it correctly handles integer values in the `counts` section of the search response.

### Search grouping
{: #search-grouping}

Group keys for analyzed text fields differ after migration.

When you migrate a {{site.data.keyword.cloudant_short_notm}} search index from Gen 1 to Gen 2, group keys for analyzed text fields are taken from the original document values. They are no longer taken from the analyzed index values.

In Gen 1, an analyzer that folds case, such as `standard`, converted the group key to lowercase. A document with the value `Brown` was grouped under `brown`. In Gen 2, the same document is grouped under `Brown`.

This difference changes the group keys that your application receives. It might cause problems if your application compares, looks up, or displays group keys that it assumes are lowercase. Documents that differ only by case, such as `Brown` and `brown`, might also appear as separate groups.

To avoid this issue, update your application to handle the original casing of group keys. Test your grouped queries after migration.

## Before you begin
{: #prereqs}

Confirm the following before you start the migration:

* You have a Gen 1 {{site.data.keyword.cloudant_short_notm}} Standard deployment to migrate.
* You have access to provision a Gen 2 deployment in the target account, resource group, and region.
* You have access to the application configuration so that you can update connection strings and credentials during cutover.
* Your application can authenticate using IAM.

We will refer to the instance being migrated as the **source** and the new instance as the **target** throughout this tutorial.

If you have more than one {{site.data.keyword.cloudant_short_notm}} instance, migrate them one at a time, starting with the least critical instance to validate the procedure before scheduling a production cutover.
{: tip}

---

## Step 1: Create target {{site.data.keyword.cloudant_short_notm}} instance
{: #create-target-instance}
{: step}

1. Use the [Getting Started guide](/docs/cloudant-gen2?topic=cloudant-gen2-getting-started-with-cloudant) to create a new {{site.data.keyword.cloudant_short_notm}} instance in the same region as the source instance.
1. Use the [Usage and Charges guide](/docs/cloudant-gen2?topic=cloudant-gen2-usage-and-charges) to confirm that the provisioned throughput capacity (reads, writes, and queries per second) on the target meets or exceeds the source. Sizing the target correctly prevents query slowdowns after cutover.
1. Use the [Locating Your Service Credentials guide](/docs/cloudant-gen2?topic=cloudant-gen2-locating-your-service-credentials) to create an IAM service credential with **Manager** access on the target instance. You will need this credential to create the target databases and authenticate the replication.
1. Note the IAM API key and the `url` of the new target instance.

## Step 2: Set up replications
{: #replication}
{: step}

For each database in the source instance, create a replication document in the `_replicator` database. The replication copies all documents and design documents from the source to the target, and runs in continuous mode so any new changes written to the source are automatically reflected in the target.

Do not create replications for internal {{site.data.keyword.cloudant_short_notm}} databases such as `_replicator` or `_users`. Copy only your own application databases.
{: important}

A replication document using IAM authentication on both source and target looks like this:

```json
{
  "_id": "mydb-migration",
  "source": {
    "url": "https://xxx-xxx-xxx-xxxx.cloudant.com/mydb",
    "auth": {
      "iam": {
        "api_key": "xju1...TxuS"
      }
    }
  },
  "target": {
    "url": "https://00000000-0000-0000-0000-00000000.abc.eu-de.cloudant.dataservices.appdomain.cloud/mydb",
    "auth": {
      "iam": {
        "api_key": "your_gen_2_api_key"
      }
    }
  },
  "create_target": true,
  "continuous": true
}
```
{: codeblock}

The `source` and `target` fields use the same database name (`mydb` in this example) but different URLs. Setting `create_target` to `true` creates the target database automatically if it does not exist. Setting `continuous` to `true` keeps the replication running so the target stays up to date as new changes arrive.

If the source instance still uses legacy authentication, you can pass the credentials inline in the source URL:

```json
{
  "_id": "mydb-migration",
  "source": "https://USERNAME:PASSWORD@xxx-xxx-xxx-xxxx.cloudant.com/mydb",
  "target": {
    "url": "https://00000000-0000-0000-0000-00000000.abc.eu-de.cloudant.dataservices.appdomain.cloud/mydb",
    "auth": {
      "iam": {
        "api_key": "your_gen2_api_key"
      }
    }
  },
  "create_target": true,
  "continuous": true
}
```
{: codeblock}

Create one replication document for each database to be copied.

## Step 3: Monitor replication progress
{: #monitoring-replications}
{: step}

Replication time depends on the number of documents in the source database, document size, and the number of deleted documents to be copied. Use the following approaches to track progress:

Follow the [Replication Scheduler documentation](/docs/cloudant-gen2?topic=cloudant-gen2-replication-guide#monitoring-replication) to check the state of each replication task. Also see the [Replication Scheduler blog post](https://blog.cloudant.com/2024/08/15/Replication-Scheduler.html){: external} for additional guidance.

### Monitor index building
{: #monitoring-index-building}

Copying the data is only part of the process. Without fully built secondary indexes, queries directed to the target database could be slow or time out.

Use the [GET /_active_tasks](/docs/apis/cloudant/cloudant-gen2#getactivetasks){: external} endpoint to check the status of index building. The response lists tasks that are currently running, including any index-building tasks. An empty response indicates that all indexes are fully built. If new data is still arriving from the source, some tasks will always be listed as the target keeps its indexes up to date — this is expected.

The most reliable way to confirm that indexes are ready is to run a representative query against the target database. If the query returns results in a timely manner, the indexes are ready and you can proceed with the switchover. If the query times out, wait and check again.

Secondary indexes do not need to be fully built before you switch over your applications, but query performance on the target may be degraded until building is complete.
{: note}

## Step 4: Switch over your applications
{: #validate-cutover}
{: step}

Because replication is continuous, there is no required write-stop or maintenance window. Switch your applications to the target when you are satisfied that replication has caught up and the target is ready for production traffic.

When you are ready to switch:

1. Update your application's connection string to use the target URL.
1. Update credentials to use the target IAM API key.
1. Update application calls and automation scripts as required.
    - {{site.data.keyword.cloudant_short_notm}} Gen 2 uses {{site.data.keyword.cloud_notm}} resource management APIs for some configuration and monitoring tasks that {{site.data.keyword.cloudant_short_notm}}-specific APIs handled in Gen 1. Review the [Gen 2 API documentation](/docs/apis/cloudant/cloudant-gen2) and update your application requests if necessary.
    - If you use a {{site.data.keyword.cloudant_short_notm}} SDK, review the compatibility notes and update your code if necessary:
        - [Go SDK](https://github.com/IBM/cloudant-go-sdk/blob/main/KNOWN_ISSUES.md#cloudant-gen-2-compatibility){: external}
        - [Java SDK](https://github.com/IBM/cloudant-java-sdk/blob/main/KNOWN_ISSUES.md#cloudant-gen-2-compatibility){: external}
        - [Node.js SDK](https://github.com/IBM/cloudant-node-sdk/blob/main/KNOWN_ISSUES.md#cloudant-gen-2-compatibility){: external}
        - [Python SDK](https://github.com/IBM/cloudant-python-sdk/blob/main/KNOWN_ISSUES.md#cloudant-gen-2-compatibility){: external}
    - Update any CLI scripts that use `ibmcloud cloudant` commands to use `ibmcloud resource` commands instead. See [Migrating from Gen 1 to Gen 2 CLI commands](/docs/cloudant-gen2?topic=cloudant-gen2-cli-migration-guide) for a side-by-side command reference.
1. Redeploy or restart your application to apply the changes.
1. Confirm that your application can read existing data and write new data on the target.

If you need to roll back before completing the cutover, reconfigure your application to point to the source instance.
{: important}

## Step 5: Complete post-migration tasks
{: #post-migration}
{: step}

After your applications are confirmed to be running on the target:

1. Stop the migration replications by deleting each replication document from the `_replicator` database, either programmatically or using the {{site.data.keyword.cloudant_short_notm}} dashboard.
1. Validate application behavior and key business workflows on the Gen 2 deployment.
1. Confirm that backup policies and alerting are configured on the Gen 2 deployment.
1. Update runbooks, inventory records, and internal documentation to reflect the new Gen 2 endpoints and credentials.
1. Delete migration-related service credentials that are no longer needed.
1. Keep the Gen 1 source instance available through your planned retention period before decommissioning it, in line with your rollback policy.
1. Delete the source instance from the {{site.data.keyword.cloud_notm}} dashboard only after validation and retention requirements are met.
1. If your source instance is hosted on a {{site.data.keyword.cloudant_short_notm}} Standard Dedicated environment, ensure that all instances hosted on that environment are migrated before decommisioning the host cluster.
1. If you migrated from a legacy dedicated-hosted service, see [Decommissioning a legacy dedicated-hosted cluster](#decommissioning-legacy-dedicated).

### Decommissioning a legacy dedicated-hosted cluster
{: #decommissioning-legacy-dedicated}

This section applies only if you migrated from an {{site.data.keyword.cloudant_short_notm}} legacy dedicated-hosted service (such an instance will  have friendly hostname such as `acmecorp.cloudant.com` rather than a hostname containing a UUID). It extends the previous post-migration tasks. If you migrated from a multi-tenant Standard plan instance or Standard Dedicated plan instance, skip this section.
{: note}

Legacy dedicated-hosted clusters don't appear in the {{site.data.keyword.cloud_notm}} dashboard, so you can't delete them by using the console, the CLI, or Terraform.

A cluster can host more than one {{site.data.keyword.cloudant_short_notm}} instance. IBM can decommission the cluster only after you migrate all of the instances that it hosts and delete all of their data.

To decommission a legacy dedicated-hosted cluster, complete the following steps:

1. Migrate every {{site.data.keyword.cloudant_short_notm}} instance that is hosted on the cluster to Gen 2, and confirm that your applications no longer use the source instances.
1. Delete all of the data on the cluster. For each instance, delete all of the databases by using the {{site.data.keyword.cloudant_short_notm}} Dashboard or the [`DELETE /{db}` API](/docs/apis/cloudant/cloudant-gen1#deletedatabase). IBM Support can't delete your data on your behalf.
1. Ask the cluster administrator to open a support ticket through the [{{site.data.keyword.cloud_notm}} Support portal](https://www.ibm.com/cloud/support){: external} to request decommissioning of the cluster.

After IBM receives a valid support ticket from the cluster administrator and confirms that all of the data is deleted, IBM removes the cluster as soon as possible.

Deleting databases is permanent. Before you delete any data, confirm that you migrated all of it successfully and that you meet your retention requirements.
{: important}
