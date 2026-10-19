---
copyright:
  years: 2026
lastupdated: "2026-10-14"

keywords: cloudant standard migration, gen1 to gen2, classic infrastructure, vpc, replication, private endpoints, iam authentication

subcollection: cloudant-gen2

---

{{site.data.keyword.attribute-definition-list}}

# Migrating {{site.data.keyword.cloudant_short_notm}} Standard from Gen 1 to Gen 2
{: #migrating-cloudant}

[Gen 2]{: tag-purple}

Use this tutorial to migrate your {{site.data.keyword.cloudant_short_notm}} Standard deployment from Gen 1 (Classic) to Gen 2 (VPC) without using the Migration hub.
{: shortdesc}

{{site.data.keyword.cloudant_short_notm}} uses continuous replication as its migration path. Because the source keeps running and replication runs in the background, this approach does not require a maintenance window or planned downtime. When you are satisfied that the target is in sync, you switch your applications over at a time of your choosing.

Migration from Gen 1 to Gen 2 changes the URL and credentials your application uses to connect to {{site.data.keyword.cloudant_short_notm}}. It is not possible to retain your original URL.
{: important}

## Key considerations before you begin
{: #key-considerations}

Review these requirements before you start the migration.

### Authentication requirement
{: #auth-requirement}

Gen 2 {{site.data.keyword.cloudant_short_notm}} supports IAM authentication only. Legacy credentials (username and password) are not available on Gen 2. Your application must be able to authenticate using IBM IAM API keys. The official {{site.data.keyword.cloudant_short_notm}} SDKs support IAM authentication. If you are using a custom HTTP client, confirm that it supports IBM IAM authentication before you begin.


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
        "api_key": "UElc7...QIaL01Bjn"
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
        "api_key": "UElc7...QIaL01Bjn"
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

Follow the [Replication Scheduler documentation](/docs/cloudant-gen2?topic=cloudant-gen2-advanced-replication#the-replication-scheduler) to check the state of each replication task. Also see the [Replication Scheduler blog post](https://blog.cloudant.com/2024/08/15/Replication-Scheduler.html){: external} for additional guidance.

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
