---

copyright:
  years: 2015, 2026
lastupdated: "2026-12-01"

keywords: standard plan, isolated plan, request class, provisioned throughput capacity, consumption, capacity, monitor usage, data usage, size limits

subcollection: cloudant-gen2

---

{{site.data.keyword.attribute-definition-list}}

# {{site.data.keyword.cloudant_short_notm}} usage and charges: storage and throughput
{: #usage-and-charges}

Learn how {{site.data.keyword.cloudant_short_notm}} measures and bills for data storage and provisioned throughput capacity, and estimate costs for the Standard and Isolated plans.
{: shortdesc}

{{site.data.keyword.cloudantfull}} measures and bills for usage based on the data stored and the provisioned throughput capacity for request classes. This topic describes how these are measured and how to estimate your usage.

This topic first describes how data storage is measured in the
{{site.data.keyword.cloudant_short_notm}} Standard and Isolated plans. Next,
it explains what provisioned throughput capacity is and how your
applications use it. By understanding these concepts, you can better estimate
{{site.data.keyword.cloudant_short_notm}} usage and charges for your needs.

## Estimating costs
{: #estimating-costs}

To determine the estimated monthly cost for a particular level of provisioned throughput and storage capacity, use the Cost Estimator on the [{{site.data.keyword.cloud}} Catalog page](https://cloud.ibm.com/catalog/services/cloudant){: external} for {{site.data.keyword.cloudant_short_notm}}.

To see estimated costs in other currencies, click **Add to estimate** on the {{site.data.keyword.cloudant_short_notm}} catalog tile. Specify the storage and capacity, and select the country whose currency you want to see.

Click **Calculate cost** and **Save**. Click **Review estimate**. Expand the estimate to see more details. If you save multiple estimates, you can click **Review estimate** to compare them.

To view and change the provisioned throughput capacity, and to see the hourly and approximate monthly costs, open the {{site.data.keyword.cloud_notm}} Dashboard. Click **Resource list** > **Services** > **your instance** > **Manage** > **Capacity**.

## Calculating data usage
{: #data-usage}

The data storage that is measured for billable purposes for a {{site.data.keyword.cloudant_short_notm}} instance includes JSON data, secondary indexes, and attachments. Although {{site.data.keyword.cloudant_short_notm}} stores data in triplicate for high availability, you are charged as if there is a single copy of your data.

| **Data storage** | **Standard Plan** | **Isolated Plan** |
|----------------------------------|-------------------------------------------------------|-------------------------------------------------------|
| **Included in plan**                | 20 GB | 20 GB |
| **Extra storage**                | Charged per GB | Charged per GB |
| **Write limit on overuse** | No | No |
{: caption="Summary of data storage on {{site.data.keyword.cloudantfull}}" caption-side="bottom"}


### Charges for data
{: #charges-for-data}

You are charged for storing data as follows:

- Data storage under 20 GB is free.
- Data storage over 20 GB is charged by the GB.
- The cost for the amount of data stored over 20 GB is calculated on an hourly basis.

For example, if your instance stores 107 GB of data for an hour, you are charged for storing 87 GB of data during that hour (107 GB minus 20 GB). At the end of the billing period, {{site.data.keyword.cloudant_short_notm}} totals the data costs for every hour, and you are billed for them. Data usage is measured once per hour.

The Standard plan has no limit on the amount of data stored. The Isolated plan is limited to 16 TB of physical storage.

## Provisioned throughput capacity units
{: #provisioned-throughput-capacity-units}

{{site.data.keyword.cloudant_short_notm}} allocates throughput capacity to your instance by using provisioned throughput capacity _units_. Each unit allows {{site.data.keyword.cloudant_short_notm}} to accept up to 100 reads, 50 writes, and 5 queries per second before it applies rate limiting.

Database operations are split into several _request classes_: reads, writes, and global queries. Each provisioned throughput capacity unit contains separate allowances for reads, writes, and global queries. To make more requests to your instance, increase the number of allocated units.

{{site.data.keyword.cloudant_short_notm}} counts the number of requests of a given class by using a sliding window over a period of one second.

For the current number of read, write, and global query operations per provisioned throughput capacity unit, see [Scaling provisioned throughput capacity](/docs/cloudant-gen2?topic=cloudant-gen2-usage-and-charges#scaling-provisioned-throughput-capacity).

### Request classes
{: #request-classes}

The request classes are described in the following table.

| **Request Class** | **Description** | **Examples / Notes** |
|-------------------|------------------|------------------------|
| **Reads** | Operations that retrieve data from the database. | <ul><li>Reading a document by `_id`</li><li>Reading multiple documents by `_id` ([`_bulk_get`][bulkget])</li><li>Partition-scoped queries using:<ul><li>Primary Index ([`_all_docs`][palldocs])</li><li>View ([`_view`][pmrview])</li><li>Search ([`_search`][psearchindex])</li><li>Cloudant Query ([`_find`][pqueryfind])</li></ul></li></ul> |
| **Writes** | Operations that create, update, or delete documents. | <ul><li>Creating a document</li><li>Updating a document</li><li>Deleting a document</li><li>Updating multiple documents ([`_bulk_docs`][bulkdocs])</li></ul> |
| **Global Queries** | Queries that access global indexes (not partition-specific). | <ul><li>Global queries using:<ul><li>Primary Index ([`_all_docs`][galldocs])</li><li>View ([`_view`][gmrview])</li><li>Search ([`_search`][gsearchindex])</li><li>Cloudant Query ([`_find`][gqueryfind])</li></ul></li></ul> |
{: caption="Request classes" caption-side="bottom"}

[galldocs]: /docs/apis/cloudant/cloudant-gen2#postalldocs
[gmrview]: /docs/apis/cloudant/cloudant-gen2#postview
[gsearchindex]: /docs/apis/cloudant/cloudant-gen2#postsearch
[gqueryfind]: /docs/apis/cloudant/cloudant-gen2#postfind
[palldocs]: /docs/apis/cloudant/cloudant-gen2#postpartitionalldocs
[pmrview]: /docs/apis/cloudant/cloudant-gen2#postpartitionview
[psearchindex]: /docs/apis/cloudant/cloudant-gen2#postpartitionsearch
[pqueryfind]: /docs/apis/cloudant/cloudant-gen2#postpartitionfind-partitioned-databases
[bulkdocs]: /docs/apis/cloudant/cloudant-gen2#postbulkdocs
[bulkget]: /docs/apis/cloudant/cloudant-gen2#postbulkget

The number of read and write operations that partition-scoped query
requests, bulk document reads, and bulk document writes use varies depending on the
number of documents that are processed.

For any HTTP request to {{site.data.keyword.cloudant_short_notm}}, you can check the `X-Cloudant-Request-Class`
[response header](/docs/apis/cloudant/cloudant-gen2#response-headers) to see the class
of the request.
{: tip}

## Provisioned throughput capacity and 429 HTTP responses
{: #provisioned-throughput-capacity-and-429-http-responses}

When your application exceeds the number of requests that the provisioned throughput units allocated to your instance allow, {{site.data.keyword.cloudant_short_notm}} rejects requests.

{{site.data.keyword.cloudant_short_notm}} measures request usage per request class over a sliding one-second window. Each
request class is measured separately. For example, if you exceed your global
query allowance, writes and reads can still continue. After your application
reduces the number of requests that it makes, {{site.data.keyword.cloudant_short_notm}} allows new requests within
a few seconds.

When a request is rejected, your application receives an HTTP [`429` Too Many Requests](/docs/apis/cloudant/cloudant-gen2#error-handling) response with a description of the error.

If your application regularly receives `429` responses, consider increasing the number of provisioned throughput capacity units that are allocated to your instance.

{{site.data.keyword.cloudant_short_notm}} provides metrics for the number of `429` responses for your instance in [{{site.data.keyword.cloud_notm}} Monitoring](/docs/cloudant-gen2?topic=cloudant-gen2-monitor-ibm-cloud-pm). Set up alerts to notify you when your application receives sustained `429` responses.
{: tip}

### 429 support in client libraries
{: #429-support-in-client-libraries}

The [supported client libraries](/docs/cloudant-gen2?topic=cloudant-gen2-client-libraries) help you handle a `429` response. For the behavior of each library when it receives `429` responses, see the documentation for that library.

By default, the supported client libraries don't automatically retry
a request when a `429` response is received.

If you're porting an existing application, it might not be able to handle a `429` response. As part of your migration verification, check that your application handles `429` responses correctly.

## Consumption of read operations by partition-scoped queries
{: #consumption-of-lookup-operations-by-partitioned-queries}

Partition-scoped queries consume provisioned throughput capacity differently from
global queries. Global queries consume a single operation that uses the _global query_ request class. Partition-scoped requests use a variable number of _read_ operations. The number of read requests that are consumed depends on the results that are returned.

Two things consume read operations:

1. The number of rows that are read from the index that is involved in the query.
2. The number of documents read from the database, if any, during the execution of the query.

There is a minimum cost of 1 read for all partition queries.
{: note}

### View queries, search queries, and `_all_docs`
{: #view-queries-search-queries-all-docs}

This section describes the following partition-scoped endpoints:

- Primary Index ([`_all_docs`][palldocs]{: external})
- View ([`_view`][pmrview]{: external})
- Search ([`_search`][psearchindex]{: external})

Read consumption is easier to calculate for these types of queries because you control whether documents are read from the database by using the
`include_docs` query parameter. Requests that don't include documents in their
responses consume fewer reads.

- Reading up to 100 rows from the index consumes one read operation.
- If you use `include_docs=true`, reading one document from the database consumes one read operation.

For these types of queries, the number of rows read from the index is the same as the number of results returned.

You can see example costs in the following table:

| Number of results | Include documents | Total Read consumption | Consumption for rows read | Consumption for documents read |
|--------------|----------------|-------------|---------------------| --- |
| 25   | No     | **1** | 1 | 0 |
| 25   | Yes    | **26** | 1 | 25 |
| 1500 | No     | **15** | 15 | 0 |
| 1500 | Yes    | **1515** | 15 | 1500 |
{: caption="Example costs" caption-side="bottom"}

To reduce read consumption for
partitioned `_all_docs`, view, and search queries, reduce your use of `include_docs=true`.

### {{site.data.keyword.cloudant_short_notm}} Query
{: #cloudant-query-ibm-cloudant}

This section describes the following partition-scoped endpoints:

- Cloudant Query ([`_find`][pqueryfind]{: external})

To calculate the read consumption for {{site.data.keyword.cloudant_short_notm}}
Query, you must first understand that {{site.data.keyword.cloudant_short_notm}} processes each
Query request in two stages:

1. Select a suitable index to use for the request based on the fields in the selector. Read the index to obtain a set of documents that _might_ match the selector.
2. Read each document in this set and perform a second match against the selector. Discard the documents that don't match the selector. Return the remainder to the client.

The cost is calculated as follows:

- Reading up to 100 rows from the index in step 1 costs one read operation.
- _Regardless of whether the document is returned in the result set_, each document read during step 2 consumes one read operation.

| Number of results | Number of rows returned by index | Total Read consumption | Consumption for rows read | Consumption for documents read |
|--------------|----------------|-------------|---------------------|---|
| 5      | 250 | **253** | 3 | 250 |
| 250 | 250 | **253** | 3 | 250 |
{: caption="Read consumption" caption-side="bottom"}

For cost-efficient use of partition-scoped {{site.data.keyword.cloudant_short_notm}} Query, create indexes that reduce the number of documents that a query reads. The [`_explain` endpoint for partition-scoped queries](/docs/apis/cloudant/cloudant-gen2#postpartitionexplain-partitioned-databases) provides detailed execution plans to help you with this task.
{: tip}

## Consumption of read and write operations by replication
{: #consumption-of-read-and-write-operations-by-replication}

[Replication](/docs/cloudant-gen2?topic=cloudant-gen2-replication-guide) between two databases consumes read capacity on the source database and write capacity on the target database. The replicator is aware of provisioned throughput limits in {{site.data.keyword.cloudant_short_notm}} and applies staggered retry logic when it encounters HTTP `429` (Too Many Requests) responses.

When you use default parameters to replicate a database with a large backlog of documents, a single replication job can consume up to 2500–3000 reads per second on the source database and several writes per second on the target database.

You can reduce the read and write capacity that a replication job consumes by adjusting [performance tuning parameters](/docs/cloudant-gen2?topic=cloudant-gen2-replication-guide#performance-tuning-parameters) in the `_replicator` document, such as `http_connections` and `worker_processes`.

For a table of recommended configurations and their estimated read capacity consumption, see [Controlling the speed of a replication job](/docs/cloudant-gen2?topic=cloudant-gen2-replication-guide#controlling-replication-speed) in the Replication guide.


## Scaling provisioned throughput capacity
{: #scaling-provisioned-throughput-capacity}

If you're building an application with {{site.data.keyword.cloudant_short_notm}}
and aren't sure how much capacity you need, start with the lowest provisioned
throughput. You can scale up as your application grows. Pricing is prorated
hourly and scaling causes no downtime, so you can safely
adjust your provisioned throughput capacity as often as needed.

Provisioned throughput capacity is adjusted in _units_ of:

- **Reads**: 100/sec
- **Writes**: 50/sec
- **Global queries**: 5/sec

Reads, writes, and global queries scale together, not independently. Choose your capacity based on your highest requirement. For example, if your application requires 1,000 reads, 5 writes, and 1 global query per second, select the number of blocks that provides 1,000 reads per second.

You can scale capacity up to 100 blocks by using the {{site.data.keyword.cloud_notm}} Dashboard or API. This capacity equals 10,000 reads per second, 5,000 writes per second, and 500 global queries per second. If you need more capacity, see the **Need additional capacity?** tab on the Capacity page.
{: note}

- You can scale Standard plan instances to any number of capacity blocks between `1` and `100`.
- You can scale Isolated plan instances to `40`, `60`, `80`, or `100` capacity blocks.

### Scaling using the {{site.data.keyword.cloud_notm}} dashboard
{: #scaling-provisioned-throughput-dashboard}

To view or change the capacity, complete the following steps.

1.  Log in to the {{site.data.keyword.cloud_notm}} Dashboard.
1.  Go to the Service Details page for the instance.
1.  Click **Manage** > **Capacity** to view the current capacity. Click **Upgrade Capacity** to change the capacity.

    ![Capacity window shows current and target capacity.](images/capacity-1.png){: caption="Capacity" caption-side="bottom"}

1.  To change the target capacity, slide the capacity slider to the setting you want.
1.  Click **Apply Changes**.

### Scaling using the API
{: #scaling-provisioned-throughput-api}

Use the Resource Controller API, CLI, or SDKs to view or change the provisioned throughput capacity of an {{site.data.keyword.cloudant_short_notm}} instance.

Use the [Get a resource instance API](/docs/apis/resource-controller/resource-controller#get-resource-instance) to view the configured capacity.
The following example is a JSON fragment:

```json
{"extensions": {"dataservices": {"cloudant": {"capacity_units": 42}}}}
```
{: codeblock}

Use the [Update a resource instance API](/docs/apis/resource-controller/resource-controller#update-resource-instance) to update capacity.

The following example is a JSON body `parameters` attribute for the Resource Controller API:

```json
{"parameters":{"dataservices": {"cloudant": {"capacity_units": 42}}}}
```
{: codeblock}

## Monitoring usage
{: #monitoring-usage}

For more information about monitoring your instance usage, see [Monitoring capacity usage](/docs/cloudant-gen2?topic=cloudant-gen2-monitoring-capacity-usage).
