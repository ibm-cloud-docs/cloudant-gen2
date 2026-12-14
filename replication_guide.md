---

copyright:
  years: 2015, 2026
lastupdated: "2026-12-14"

keywords: replication, configuring replication, _replicator database, start replicating with dashboard, run replication across different accounts, run replication on source or destination, checkpoints, permissions, two-way replication, continuous replication, filtered replication, selector, monitoring replication, replication scheduler, replication states, tuning replication speed, throttling replication, bulk get

subcollection: cloudant-gen2

---

{{site.data.keyword.attribute-definition-list}}

# Replicating data between {{site.data.keyword.cloudant_short_notm}} databases
{: #replication-guide}

Replicate data between {{site.data.keyword.cloudant_short_notm}} databases in the same instance, across instances, or across regions. Configure, start, stop, and filter replications.
{: shortdesc}

Replication is the act of copying data from one database to another in the same {{site.data.keyword.cloudantfull}} instance,
across instances or across regions.

Replication can be used for:

- Keeping two or more copies of a {{site.data.keyword.cloudant_short_notm}} database in sync across multiple regions. The distributed copies can be used to engineer very high availability systems.
- Having another copy of critical data in a second location as form of backup.
- Filtering a database to remove unwanted documents.
- Creating an aggregate database fed from multiple smaller feeder databases.
- Edge devices syncing data with a cloud database to power offline-first apps.

## How does replication work?
{: #how-does-replication-work}

Replication consists of three actors:

- The _source_. The {{site.data.keyword.cloudant_short_notm}} database that contains the data to be written to the target.
- The _target_. The {{site.data.keyword.cloudant_short_notm}} database where data from the source is written.
- The _mediator_. The {{site.data.keyword.cloudant_short_notm}} instance that administers the replication process. This can be either the _source_ or _target_ instance, or an entirely different {{site.data.keyword.cloudant_short_notm}} instance.

Replication data logically flows in one direction only: from the _source_ to the _target_. Changes that occur on the _source_ are grafted onto data that exists in the _target_ database. If two-way synchronization is required, then two separate replications are needed: one for data flowing from A to B, and another for data flowing from B to A.

Replications are started by writing a document to the `_replicator` database on the _mediator_ (remember that the _mediator_ can be either the _source_ or _target_ {{site.data.keyword.cloudant_short_notm}} service, or a third party). The following example replicates database `a` on one {{site.data.keyword.cloudant_short_notm}} instance to database `b` on another:

```json
{
  "_id": "a_to_b",
  "source": {
    "url": "https://00000000-0000-0000-0000-00000000.private.abc.cloudant.eu-de.dataservices.appdomain.cloud/a",
    "auth": {
      "ibm": {
        "iam": {
          "api_key": "MY_IAM_API_KEY"
        }
      }
    }
  },
  "target": {
    "url": "https://11111111-1111-1111-1111-11111111.private.def.cloudant.eu-gb.dataservices.appdomain.cloud/b",
    "auth": {
      "ibm": {
        "iam": {
          "api_key": "MY_IAM_API_KEY"
        }
      }
    }
  }
}
```
{: codeblock}

Choose a meaningful `_id` for your replicator document so that you can see at-a-glance the replication's function, for example, "orders-london-to-washington-continuous".
{: tip}

After the document is written to the `_replicator` database on the _mediator_ instance, the {{site.data.keyword.cloudant_short_notm}} service begins a repeating sequence of steps:

1. A batch of changes is read from the _source_ instance. This step uses the [Changes feed](/docs/apis/cloudant/cloudant-gen2#postchanges-changes) API endpoint, which provides a list of document revisions that occurred since the last checkpoint.
2. The _target_ database is queried to determine whether it already contains the changes from step 1. This step uses batched calls to the [_revs_diff](/docs/apis/cloudant/cloudant-gen2#postrevsdiff) API endpoint. Given a list of document revisions, the target replies with revisions that it does not already have. This is an optimization that avoids sending redundant data to the target.
3. The revisions needed by the target are fetched from the _source_ using the [Document fetch](/docs/apis/cloudant/cloudant-gen2#getdocument) API endpoint.
4. Batches of document revisions from step 3 are written to the _target_ database using the [Bulk write](/docs/apis/cloudant/cloudant-gen2#postbulkdocs) API endpoint. Document revisions written might include newly created documents, updates to existing documents, conflicted revisions, or document deletions.
5. The progress state of the replication job is recorded to the _source_ and _target_ databases as local checkpoint documents. Checkpoints allow a stopped replication to resume from the last saved position.

Steps 1 through 5 are repeated until there are no more changes for one-shot replications, or indefinitely for continuous replications.

For replications mediated by {{site.data.keyword.cloudant_short_notm}} Gen 2, the `source` and `target` must be {{site.data.keyword.cloudant_short_notm}} Gen 2 instances and the URLs supplied must be each instance's **private endpoint**.
{: important}

If the target {{site.data.keyword.cloudant_short_notm}} Gen 2 instance is protected by context-based restrictions, you must add {{site.data.keyword.cloudant_short_notm}} as a **Service** location that is allowed to access the target instance. For more information, see [Creating network zones](/docs/cloudant-gen2?topic=cloudant-gen2-cbr#network-zone).
{: important}

For replications where the `source` or `target` is {{site.data.keyword.cloudant_short_notm}} Gen 1, Apache CouchDB, or [PouchDB](https://pouchdb.com/){: external}, a {{site.data.keyword.cloudant_short_notm}} Gen 2 database can be the `source` or the `target`, and the Gen 2 URLs supplied must be the instance's **public endpoint**. Such replications cannot be mediated by {{site.data.keyword.cloudant_short_notm}} Gen 2.
{: important}

Data transferred during replication includes new documents, updates to existing documents, deletions, conflicting document revisions, and attachments.

The source database remains unaltered by replication,
apart from checkpoint data that is written to it to allow replications to resume from the last known position. Any pre-existing data in the target database remains.

## Configuring replication
{: #configuring-replication}

At a minimum, a `_replicator` document configures the `source` and `target` of the replication. The [API documentation](/docs/apis/cloudant/cloudant-gen2#postreplicator) describes each configuration option. The most commonly used options include:

| `_replicator` document key    | Description                                                                                                                                                                                                                                                                             | Default |
| ----------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| `source.url`                  | The URL of the database to copy data from, including the database name.                                                                                                                                                                                                                 |         |
| `source.auth.ibm.iam.api_key` | The IBM IAM API key that has at least `Reader` and `Checkpointer` access to the source database.                                                                                                                                                                                        |         |
| `source.headers`              | An object defining HTTP headers to supply when API calls are made to the `source` instance.                                                                                                                                                                                             |         |
| `target.url`                  | The URL of the database to write data to, including the database name.                                                                                                                                                                                                                  |         |
| `target.auth.ibm.iam.api_key` | The IBM IAM API key that has at least `Writer` access to the target database.                                                                                                                                                                                                           |         |
| `target.headers`              | An object defining HTTP headers to supply when API calls are made to the `target` instance.                                                                                                                                                                                             |         |
| `continuous`                  | A `continuous: false` replication proceeds until all changes from the `source` have been copied to the `target` and then stops. A `continuous: true` replication continues copying new changes from `source` to `target` indefinitely until stopped.                                      | `false` |
| `create_target`               | If `true`, the replicator creates the `target` database before starting the replication job.                                                                                                                                                                                            | `false` |
| `since_seq`                   | If supplied, the replication begins from this source database sequence token instead of `0`.                                                                                                                                                                                            | `0`     |
| `use_bulk_get`                | If `true`, the `_bulk_get` API is used to fetch documents from the `source` in bulk, which can increase the replication rate.                                                                                                                                                          | `false` |
| `winning_revs_only`           | If `true`, only winning revisions are copied from `source` to `target` (conflicted revisions are not copied). Use this option only when cleaning up a database with many conflicts.                                                                                                    | `false` |
| `selector`                    | When a Cloudant Query selector object is supplied, only documents matching the selector are copied from `source` to `target`.                                                                                                                                                          |         |
{: caption="Common replication document parameters" caption-side="bottom"}

## How to start replicating with the dashboard
{: #how-to-start-replicating-with-the-dashboard}

The {{site.data.keyword.cloudant_short_notm}} Dashboard provides a convenient user interface to trigger replication.
In the navigation menu of the {{site.data.keyword.cloudant_short_notm}} dashboard, click **Replication**, and then click **Start replication**.
Complete the following Replication form:

![This screen capture shows the replication form with all the proper fields filled out. There is a source section, which is the local database, and a target section, which is the new database and the authentication. In the Options section, you select one time replication or repeating, and add a replication document.](images/replication_guide_2.png){: caption="Replication form" caption-side="bottom"}

Use IAM API keys for authentication when setting up replication and remember to use private endpoints when setting up Gen 2 -> Gen 2 replications.
{: important}

Using the form, define the source and target databases,
then click **Start replication**.

The status of each replication task can be seen by clicking **Replication**.
Each job changes state from `Running` to `Completed` as it progresses. The following screen capture shows the `Completed` state.

![Under the State field in the table, you see Completed.](images/replication_guide_4.png){: caption="Completed state" caption-side="bottom"}

## How to start replication using the API and SDKs
{: #how-to-start-replication-using-the-api-and-sdks}

You can trigger and manage replication programmatically by creating a replication document in the `_replicator` database.
You can create this document by sending a `PUT` request to `/_replicator/{doc_id}` using HTTP or by using the official {{site.data.keyword.cloudant_short_notm}} SDKs.

When you create a replication document, specify the source and target database URLs and credentials.
For {{site.data.keyword.cloudant_short_notm}} Gen 2 instances, supply the private endpoints in the `url` parameters and provide IAM API keys in the `auth.ibm.iam.api_key` object.
Once the document is stored in the `_replicator` database, the replication scheduler detects it and initializes the task.

See the following examples to start a replication using cURL and the {{site.data.keyword.cloudant_short_notm}}:

```sh
curl -X PUT "$SERVICE_URL/_replicator/a_to_b" \
  -H "Authorization: Bearer $BEARER_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "source": {
      "url": "https://00000000-0000-0000-0000-00000000.private.abc.cloudant.eu-de.dataservices.appdomain.cloud/source_db",
      "auth": {
        "ibm": {
          "iam": {
            "api_key": "MY_IAM_API_KEY"
          }
        }
      }
    },
    "target": {
      "url": "https://11111111-1111-1111-1111-11111111.private.def.cloudant.eu-gb.dataservices.appdomain.cloud/target_db",
      "auth": {
        "ibm": {
          "iam": {
            "api_key": "MY_IAM_API_KEY"
          }
        }
      }
    },
    "create_target": true,
    "continuous": true
  }'
```
{: codeblock}
{: curl}

For more information about all available configuration fields, see the [Create or modify a replication document API documentation](/docs/apis/cloudant/cloudant-gen2#putreplicationdocument).

## How to stop and resume a replication
{: #how-to-stop-and-resume-a-repliation}

Stopping a replication is as simple as deleting the replication definition from the `_replicator` database. This can be achieved using:

- The {{site.data.keyword.cloudant_short_notm}} Dashboard. Press the trash can icon next to the replication to be stopped in the list of replication documents.
- The API/SDKs. See [Cancelling a Persistent Replication](/docs/apis/cloudant/cloudant-gen2#deletereplicationdocument) in the API docs.

If the same replication is recreated, with the same source and target URLs (and the same `selector` filter, if present), {{site.data.keyword.cloudant_short_notm}} will use previously saved checkpoints to resume the replication from where it left off.

## Permissions
{: #permissions}

IAM `Manager` access is necessary to create a `_replicator` database and to insert a document into it.
The IAM credentials that are supplied in the source and target parameters do not require full `Manager` permissions. The replicator needs:

- At least `Reader` and `Checkpointer` access at the source side.
- At least `Reader` and `Writer` access at the target side.

## Filtered replication
{: #filtered-replications-repl-guide}

By default, replication copies every document change from the source database to the target database.
Filtered replication allows you to select a specific subset of documents to replicate.

Filtered replication is useful in several scenarios:

- **Partitioning data by user or tenant**: You can replicate only the documents that belong to a specific user to a mobile device or a dedicated database.
- **Database migration and archiving**: You can split a large database into smaller, domain-specific databases or copy only non-deleted documents to a new database.
- **Excluding design documents**: You can copy application data without replicating index definitions and design documents.
- **Excluding deleted documents**: You can copy application data without replicating documents that have been deleted (tombstones).

### How filtering works
{: #how-filtering-works}

During filtered replication, the filter is evaluated on the source database when it generates the changes feed.
Only document revisions that satisfy the filter criteria are returned in the changes feed and transferred to the target database.

You can configure filtering by with:

`selector`
:   A {{site.data.keyword.cloudant_short_notm}} Query selector object that specifies which documents to replicate based on field values. This method is recommended because it is evaluated natively in the database engine and does not require design documents.

`doc_ids`
:   An array of specific document IDs to copy. This method is ideal when you know the exact list of documents to replicate.

### Filtering with a selector
{: #filtering-with-a-selector}

Using a `selector` is the preferred and most efficient method for filtered replication.
You define a standard {{site.data.keyword.cloudant_short_notm}} Query selector inside the replication document.

See the following example replication document that uses a `selector` to copy only documents where `type` is `user` and `status` is `active`:

```json
{
  "_id": "filtered_replication_selector",
  "source": {
    "url": "https://00000000-0000-0000-0000-00000000.private.abc.cloudant.eu-de.dataservices.appdomain.cloud/source_db",
    "auth": {
      "ibm": {
        "iam": {
          "api_key": "MY_IAM_API_KEY"
        }
      }
    }
  },
  "target": {
    "url": "https://11111111-1111-1111-1111-11111111.private.def.cloudant.eu-gb.dataservices.appdomain.cloud/target_db",
    "auth": {
      "ibm": {
        "iam": {
          "api_key": "MY_IAM_API_KEY"
        }
      }
    }
  },
  "selector": {
    "type": "user",
    "status": "active"
  }
}
```
{: codeblock}

#### Example selector patterns
{: #example-selector-patterns}

You can use the full power of [{{site.data.keyword.cloudant_short_notm}} Query selector syntax](/docs/cloudant-gen2?topic=cloudant-gen2-selector-syntax) to define filtering rules. The following examples demonstrate common selector patterns:

- **Filter by date or timestamp**: Copy documents created on or after a specific date.

  ```json
  "selector": {
    "created_at": {
      "$gte": "2024-01-01T00:00:00Z"
    }
  }
  ```
  {: codeblock}

- **Filter by document ID range**: Copy documents within a specific key range (such as partitioned or prefixed IDs).

  ```json
  "selector": {
    "_id": {
      "$gte": "tenant_100:",
      "$lte": "tenant_100:\ufff0"
    }
  }
  ```
  {: codeblock}

- **Exclude deleted documents (tombstones)**: Copy only active documents and omit deletion markers.

  ```json
  "selector": {
    "_deleted": {
      "$exists": false
    }
  }
  ```
  {: codeblock}

- **Exclude design documents**: Copy only application data documents and omit design documents.

  ```json
  "selector": {
    "_id": {
      "$regex": "^(?!_design/)"
    }
  }
  ```
  {: codeblock}

- **Combine multiple conditions**: Use combination operators (such as `$or` and `$and`) to filter across multiple fields.

  ```json
  "selector": {
    "type": "order",
    "$or": [
      { "status": "shipped" },
      { "status": "delivered" }
    ],
    "total": {
      "$gte": 50
    }
  }
  ```
  {: codeblock}

### Performance considerations and best practices
{: #filtered-replication-performance}

When you use filtered replication, keep the following considerations in mind:

- **No index acceleration**: Filtered replication does not use secondary indexes (such as {{site.data.keyword.cloudant_short_notm}} Query JSON indexes or MapReduce views) to find matching documents. The source changes feed must sequentially scan through every change in the source database.
- **Filter sparsity penalty**: If only a small percentage of documents match the filter (for example, 100 matching documents out of 1,000,000 changes), the source must still inspect all 1,000,000 changes. This scan can consume substantial CPU resources on the source database and slow replication progress.
- **Handling deleted documents**: When a document is deleted, {{site.data.keyword.cloudant_short_notm}} retains a tombstone containing only `_id`, `_rev`, and `_deleted: true`. Selectors that match specific user fields evaluate to `false` for deleted documents because those fields no longer exist. As a result, deletions will not replicate to the target database unless your selector explicitly accommodates deleted documents.
- **Do not use for operational queries**: Filtered replication and filtered changes feeds are designed for data synchronization, not for ad-hoc querying. For operational queries, use {{site.data.keyword.cloudant_short_notm}} Query, MapReduce views, or search indexes.
- **Prefer `selector` over filter functions**: The `selector` method executes in the core database engine and performs significantly better than JavaScript filter functions, which require serializing documents to a JavaScript process.

For more information, see the [Filtered Replication blog post](https://blog.cloudant.com/2019/12/13/Filtered-Replication.html){: external}.

## Monitoring replications
{: #monitoring-replication}

{{site.data.keyword.cloudant_short_notm}} uses a built-in replication scheduler to manage, execute, and monitor all replication tasks.
The scheduler manages a pool of worker slots and automatically rotates active jobs when there are more replication tasks than available slots.

You can monitor replication progress, job health, and performance statistics through the scheduler endpoints:

- `GET /_scheduler/jobs`: Returns a list of active replication jobs that are currently managed by the scheduler.
- `GET /_scheduler/docs`: Returns the state of all replication documents in the `_replicator` database.
- `GET /_scheduler/docs/_replicator/$DOCID`: Returns detailed status, history, and statistics for a specific replication document.

### Checking replication status
{: #checking-replication-status}

To retrieve the status of a specific replication job, send a `GET` request to `/_scheduler/docs/_replicator/<replication_doc_id>`:

```sh
curl "$SERVICE_URL/_scheduler/docs/_replicator/a_to_b"
```
{: codeblock}
{: curl}

See the following example response:

```json
{
  "database": "_replicator",
  "doc_id": "a_to_b",
  "id": "c1f7f98504eb...",
  "source": "https://00000000-0000-0000-0000-00000000.private.abc.cloudant.eu-de.dataservices.appdomain.cloud/a",
  "target": "https://11111111-1111-1111-1111-11111111.private.def.cloudant.eu-gb.dataservices.appdomain.cloud/b",
  "state": "running",
  "start_time": "2024-08-15T10:00:00Z",
  "last_updated": "2024-08-15T10:05:00Z",
  "info": {
    "changes_pending": 0,
    "checkpointed_source_seq": "100-g1AAAA...",
    "doc_write_failures": 0,
    "docs_read": 1500,
    "docs_written": 1500,
    "missing_revisions_found": 1500,
    "revisions_checked": 1500,
    "source_seq": "100-g1AAAA..."
  },
  "history": [
    {
      "type": "started",
      "timestamp": "2024-08-15T10:00:00Z"
    }
  ]
}
```
{: codeblock}

### Understanding replication states
{: #replication-scheduler-states}

The `state` field indicates the current lifecycle status of the replication task:

`initializing`
:   The replication document is added to the `_replicator` database and is being parsed by the scheduler.

`pending`
:   The replication task is valid and waiting in the queue for an available scheduler execution slot.

`running`
:   The replication job is actively running and transferring documents from the source database to the target database.

`crashing`
:   The job encountered a temporary error (such as a network timeout or rate limit). The scheduler automatically retries the job using exponential backoff.

`completed`
:   The replication job has finished copying all changes from the source to the target. This state applies only to one-shot (non-continuous) replications.

`failed`
:   A non-recoverable error occurred (such as invalid credentials or missing source/target database). The scheduler does not retry the job until you fix and update the replication document.

### Monitoring replication health and progress
{: #monitoring-replication-health-and-progress}

The `info` object in the scheduler response provides real-time metrics to help you assess replication health:

`changes_pending`
:   The estimated number of document changes on the source database that have not yet been copied to the target. For continuous replications, a consistently rising `changes_pending` value indicates replication lag.

`docs_read`
:   The total number of document revisions read from the source database.

`docs_written`
:   The total number of document revisions successfully written to the target database.

`doc_write_failures`
:   The number of documents that failed to write to the target. This number is normally `0`. Non-zero values might indicate document size limit violations or write authorization issues.

`checkpointed_source_seq`
:   The latest source sequence token stored in the replication checkpoint document.

`history`
:   An array that records recent events, state transitions, and error messages for the replication task. Inspect this array if a job enters the `crashing` or `failed` state.

For more information, see [The Replication Scheduler](https://blog.cloudant.com/2024/08/15/Replication-Scheduler.html){: external}.

## Tuning replication speed
{: #tuning-replication-speed}

By default, {{site.data.keyword.cloudant_short_notm}} replication runs as fast as possible to copy data from the source database to the target database.
Choosing the right replication speed is a tradeoff between completing the replication quickly and preserving provisioned throughput capacity for application workloads.

Replication consumes read capacity on the source database and write capacity on the target database.
On a database with a large backlog of documents, an unthrottled replication job can consume up to 2500–3000 reads per second on the source database.
If your instance has a lower provisioned throughput limit, an unthrottled replication job can consume all available read capacity, causing application requests to receive HTTP `429` (Too Many Requests) responses.

Although the replication scheduler automatically handles HTTP `429` errors by using exponential backoff, throttling replication in advance prevents replication from competing with primary application traffic.

### Performance tuning parameters
{: #performance-tuning-parameters}

You can control replication speed by setting tuning parameters in the `_replicator` document:

`worker_processes`
:   The number of parallel worker processes that are spawned by the replicator. The default value is `4`. Reducing this value limits concurrency and reduces throughput.

`http_connections`
:   The maximum number of simultaneous HTTP connections that the replicator opens. The default value is `20`. Lowering this parameter restricts the number of concurrent network requests sent to the endpoints.

`worker_batch_size`
:   The number of document revisions that are processed per worker batch. The default value is `500`.

`checkpoint_interval`
:   The interval in milliseconds at which the replicator saves progress checkpoints to the source and target databases. The default value is `30000` (30 seconds).

`use_bulk_get`
:   When set to `true`, the replicator uses the `_bulk_get` endpoint to fetch document batches rather than individual documents. This option accelerates replication on high-capacity instances, but consumes more read capacity. The default value is `false`.

### Controlling the speed of a replication job
{: #controlling-replication-speed}

The following table lists recommended configurations for `http_connections` and `worker_processes` to control the read capacity consumed on the source database:

| `http_connections` | `worker_processes` | Approximate maximum reads per second on source database |
| ------------------ | ------------------ | ------------------------------------------------------- |
| 2                  | 1                  | 200                                                     |
| 6                  | 2                  | 1000                                                    |
| 12                 | 3                  | 2000                                                    |
| 20                 | 4                  | 3000 (Default)                                          |
{: caption="Replication configuration and estimated read capacity usage" caption-side="bottom"}

### Configuring a throttled replication
{: #configuring-throttled-replication}

To run a low-impact background replication that consumes minimal read capacity, set `worker_processes` to `1` and `http_connections` to `2`.

See the following example replication document with throttled settings:

```json
{
  "_id": "throttled_replication_job",
  "source": {
    "url": "https://00000000-0000-0000-0000-00000000.private.abc.cloudant.eu-de.dataservices.appdomain.cloud/source_db",
    "auth": {
      "ibm": {
        "iam": {
          "api_key": "MY_IAM_API_KEY"
        }
      }
    }
  },
  "target": {
    "url": "https://11111111-1111-1111-1111-11111111.private.def.cloudant.eu-gb.dataservices.appdomain.cloud/target_db",
    "auth": {
      "ibm": {
        "iam": {
          "api_key": "MY_IAM_API_KEY"
        }
      }
    }
  },
  "http_connections": 2,
  "worker_processes": 1
}
```
{: codeblock}

### Maximizing replication speed
{: #maximizing-replication-speed}

If you are running replication on instances with high provisioned throughput capacity and want to copy data as fast as possible, enable `"use_bulk_get": true` and use higher values of `http_connetions` and `worker_processes`:

```json
{
  "_id": "high_throughput_replication_job",
  "source": {
    "url": "https://00000000-0000-0000-0000-00000000.private.abc.cloudant.eu-de.dataservices.appdomain.cloud/source_db",
    "auth": {
      "ibm": {
        "iam": {
          "api_key": "MY_IAM_API_KEY"
        }
      }
    }
  },
  "target": {
    "url": "https://11111111-1111-1111-1111-11111111.private.def.cloudant.eu-gb.dataservices.appdomain.cloud/target_db",
    "auth": {
      "ibm": {
        "iam": {
          "api_key": "MY_IAM_API_KEY"
        }
      }
    }
  },
  "use_bulk_get": true,
  "http_connections": 40,
  "worker_processes": 8
}
```
{: codeblock}

For more information, see the [Throttling Replication blog post](https://blog.cloudant.com/2024/02/01/Throttling-Replication.html){: external}.
