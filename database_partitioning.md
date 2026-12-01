---

copyright:
  years: 2017, 2026
lastupdated: "2026-12-01"

keywords: database shards, non-partitioned databases, partition key, global query, partition query, create partition database, create partition query index, partition search, tutorials, cardinality, partitioned

subcollection: cloudant-gen2

---

{{site.data.keyword.attribute-definition-list}}

# Database partitioning in {{site.data.keyword.cloudant_short_notm}}: when to use it
{: #database-partitioning}

Learn when to use partitioned databases in {{site.data.keyword.cloudant_short_notm}}, how partition keys and indexes work, and how to decide whether your data model suits partitioning.
{: shortdesc}

As described in [How data is stored](/docs/cloudant-gen2?topic=cloudant-gen2-how-is-data-stored-in-ibm-cloudant-),
partitioned databases allow your application to co-locate documents on the same
shard by using the document partition key. This topic helps you determine whether your
data model is suited for use with partitioned databases.

{{site.data.keyword.cloudantfull}} supports two types of databases:

Non-partitioned
:   The default type. The database assigns documents to shards automatically to balance the workload.

Partitioned
:   Document IDs contain an application-specified partition key that affects how data is allocated to shards.

{{site.data.keyword.cloudant_short_notm}} recommends that you use a partitioned
database only where the data model allows for logical partitioning of documents
into many (500+) partitions. For help with deciding whether your application can use partitioned databases, see [Determining partitioned database suitability](#determining-partitioned-database-suitability).
{: note}

From an application perspective, the key difference between a non-partitioned database and a partitioned database is how you can query your data:

- A non-partitioned database allows only global secondary indexes to be created and queried.
- A partitioned database allows both global and partitioned secondary indexes to be created and queried.

This topic contains more detail about the use cases for each index type.

## Limits for partitioned databases
{: #limits-for-partitioned-databases}

Partitioned databases have limits on the number of indexes and the total size of
all documents with the same partition key.

Partition-scoped queries have a shorter service-enforced timeout than global
queries and a smaller limit on the total documents that can be retrieved in one
HTTP request.

For details about these restrictions, see [{{site.data.keyword.cloudant_short_notm}} Limits](/docs/cloudant-gen2?topic=cloudant-gen2-limits).

## Reasons to use a partitioned database
{: #reasons-to-use-a-partitioned-database}

Partitioned databases are ideal when your application benefits from grouping related documents and needs predictable, scalable query performance.

A partitioned database offers both partition-scoped and global querying.
Partition-scoped querying takes advantage of the co-location of documents with
a given partition key, enabling more efficient and scalable query performance.
For workloads that can be expressed in terms of a partition key, this can
significantly reduce query latency and decrease costs.

Partitioning is especially valuable when your application needs predictable
performance at scale. Partition-scoped queries that use
indexes effectively remain fast even as the data set grows. These queries can scale efficiently
across up to 64 shards. Partitioned databases are suited for
high-throughput, low-latency workloads.

Typically, when the data set requires many database shards, applications use
partition-scoped queries for latency-sensitive operations, while global queries
are reserved for less time-critical tasks such as batch processing.

## Reasons partitioned databases might not be suitable
{: #reasons-partitioned-databases-might-be-a-bad-fit}

Partitioned databases require careful data modeling and might require duplicating
indexes. For many use cases, this extra effort doesn't pay off.

Partitioned databases offer performance benefits when used appropriately.
However, they introduce constraints that might not align with every workload. You must
define a meaningful partition key for your applications that groups related
documents and supports efficient querying. If each document has a unique key, or
if there are too few partition keys, partitioned databases are likely to perform
worse than non-partitioned databases.

Partition-scoped queries require you to create partitioned indexes. Depending on the access
patterns of your application, you might need to maintain both global and partitioned indexes.

## Determining partitioned database suitability
{: #determining-partitioned-database-suitability}

Now that you understand the advantages and disadvantages of partitioned databases,
the next step is to determine whether your data model works well with a
partitioned database.

Evaluate your data model and application needs against the following criteria:

1. **A high cardinality of partition keys is essential**. The number of distinct partition keys must be _far greater_ than the number of shards.
1. **Query load must be evenly distributed**. If most queries target a single partition key, hot spots can occur and degrade performance.
1. **Partition keys must group related documents**. If each key maps to only one document, partitioning offers little benefit.

### Good and bad partition key examples
{: #good-and-bad-partition-key-examples}

The following table shows some use cases, with good and bad choices for a
partition key.

| Use case                   | Partition key | Good or bad | Reason |
|---|---|---|---|
| E-commerce system - orders |  `customer_id`       | Good | High cardinality and queries are spread across many customers.                                                             |
| E-commerce system - orders |  `order_id`       | Bad | One document per partition; no grouping or reuse.                                                             |
| E-commerce system - orders |  `status`        | Bad | Low cardinality of status values (provisional, paid, refunded, canceled) creates too few partitions.  |
| E-commerce system - orders |  `country_code`        | Bad | Low cardinality; a few countries dominate traffic.   |
| IoT - sensor readings      |  `device_id`     | Good | Many devices generate data, distributing load evenly. |
| IoT - sensor readings      |  `reading_id`     | Bad | Unique per document; partitions contain only one item. |
| IoT - sensor readings      |  `date`          | Bad | Most queries target recent dates, causing hot spots.                                  |
| IoT - sensor readings | `region`                     | Bad      | Few regions may dominate traffic, leading to imbalance.                |
{: caption="Good and bad choices for a partition key" caption-side="bottom"}

For some use cases, no viable partition key exists. In
these situations, a non-partitioned database is the best choice. For example, consider a
database of users that stores email addresses, password hashes, and last-login
dates. None of these fields is a suitable partition key, so you must use a
non-partitioned database.

## Creating partitioned databases and indexes
{: #creating-partitioned-databases-and-indexes}

You must decide whether to partition at database creation time. When you create
a database, use the `partitioned` query string parameter to set whether the
database is partitioned. The default for `partitioned` is `false`.

Similarly, an index is either _global_ or _partitioned_. You set this value when
you create an index by using the `partitioned` field in your design document. All
indexes in the design document inherit the `partitioned` field of the design
document. To query a partitioned index, you use _partition-scoped queries_
that include the partition key in your request.

The partitioning type of an index or database can't be changed after it is created.

You can make partition-scoped queries only to partitioned indexes. Similarly,
you can make global queries only to global indexes.
{: note}

### Querying
{: #querying}

{{site.data.keyword.cloudant_short_notm}} supports both global and
partition-scoped querying. To use both types effectively, create separate indexes
for each query scope.

Global queries perform well in databases with low shard counts (16 or fewer).
However, they become less suitable for latency-sensitive operations as the number of
shards increases. In contrast, partition-scoped queries scale efficiently with
larger shard counts. They are the preferred option for applications that require
predictable, low-latency performance for large data sets.

To benefit from partition-scoped querying, most application queries
must target specific partition keys. This approach allows the database to take advantage
of document co-location and deliver consistent performance at scale.

For details about how global and partition-scoped queries affect the performance of your database operations, see [How sharding affects database performance](/docs/cloudant-gen2?topic=cloudant-gen2-how-is-data-stored-in-ibm-cloudant-#how-does-sharding-affect-performance-).

### Global querying
{: #global-querying}

You can make global queries by using:

- [Views](/docs/apis/cloudant/cloudant-gen2#postview)
- [{{site.data.keyword.cloudant_short_notm}} Query](/docs/apis/cloudant/cloudant-gen2#postfind)
- [Search](/docs/apis/cloudant/cloudant-gen2#postsearch)

Creating a global index is the default. You can also explicitly create a global index by using `"options.partitioned": false` in your design document:

```json
{
  "options": {
    "partitioned": false
  },
  "views": {
    "by-device": {
      "map": "function(doc) { emit(doc.deviceID, doc.infrastructureID) }"
    }
  }
}
```
{: codeblock}

### Partition-scoped querying
{: #partition-querying}

You can make partition-scoped queries by using:

- [Views](/docs/apis/cloudant/cloudant-gen2#postpartitionview)
- [{{site.data.keyword.cloudant_short_notm}} Query](/docs/apis/cloudant/cloudant-gen2#postpartitionfind-partitioned-databases)
- [Search](/docs/apis/cloudant/cloudant-gen2#postpartitionsearch)

To create a partitioned index that supports partition-scoped queries, specify `"options.partitioned": true` in your design document:

```json
{
  "options": {
    "partitioned": true
  },
  "views": {
    "by-device": {
      "map": "function(doc) { emit(doc.deviceID, doc.infrastructureID) }"
    }
  }
}
```
{: codeblock}

## Partitioned databases tutorials
{: #partitioned-databases-tutorials}

Partitioned databases can be difficult to understand in the abstract. The following two examples show the concepts in action:

1. [Creating an IoT historian using partitioned databases](/docs/cloudant-gen2?topic=cloudant-gen2-creating-an-iot-historian-using-partitioned-databases) is a deep dive into partitioned databases with examples in several programming languages.
1. The blog article [Partitioned databases and Node.js](https://blog.cloudant.com/2019/05/24/Partitioned-Databases-with-Cloudant-Libraries.html){: external} includes how to create a partitioned database, search, views, and a global index.
