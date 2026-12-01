---

copyright:
  years: 2017, 2026
lastupdated: "2026-12-01"

keywords: how data is stored, sharding and performance, work with shards, shard count, replica count

subcollection: cloudant-gen2

---

{{site.data.keyword.attribute-definition-list}}

# How {{site.data.keyword.cloudant_short_notm}} stores data in shards and replicas
{: #how-is-data-stored-in-ibm-cloudant-}

Learn how {{site.data.keyword.cloudant_short_notm}} splits databases into shards and replicas, how documents map to shards, and how shard counts affect database performance.
{: shortdesc}

Every database in {{site.data.keyword.cloudantfull}} consists of one or more distinct _shards_, where the number of shards is referred to as `Q`. A shard contains a distinct subset of documents from the database.

## Database sharding
{: #sharding}

Every {{site.data.keyword.cloudantfull}} database is formed of `Q` shards, and all `Q` shards together contain the data within a database. Each shard is replicated three times. Each replica is stored on a different server, and replicas are spread across availability zones within a single region. These _shard replicas_ provide high availability within a region.

![A single database is split into Q shards, which are each stored in triplicate on three separate servers.](images/sharding_database.svg){: caption="Data storage" caption-side="bottom"}

{{site.data.keyword.cloudantfull}} creates databases with a default value for `Q` based on typical workloads and might update this default over time. The number of replicas for each shard is always three to balance performance and data safety.

## Document ID and shard mapping explained
{: #how-are-documents-assigned-to-shards}

Documents are assigned to shards differently depending on whether the database is a _partitioned_ or _non-partitioned_ database. You select the type of database when you create it. The default type is non-partitioned.

In a non-partitioned database, the full document `id` is treated as an opaque
string by the database. In contrast, the document `id` in a partitioned database
is split into two parts, separated by a colon (`:`). The first part is called
the _partition key_. The second part is again treated as an opaque string by the
database. This difference in how the database handles document `id` fields is
key to how documents are assigned to shards.

| Database type | Document ID format | Document assignment |
|---|---|---|
| Non-partitioned | Single opaque string | Assigned to shard using hash of entire ID  |
| Partitioned | Two-part: first part is partition key | Assigned to shard using hash of partition key only |
{: caption="How database type affects document shard placement" caption-side="bottom"}

When you use a partitioned database, the partition key gives
applications greater control of document co-placement on
shards. For more information about this feature, see [Database
partitioning](/docs/cloudant-gen2?topic=cloudant-gen2-database-partitioning).

Regardless of the database type, document assignment to a shard is
deterministic, so the same document is always assigned to the same shard.
This assignment is the same even if the document is deleted and re-created.

![A single document is assigned to a single shard so ends up in three shard replicas on three separate servers. ](images/sharding_document.svg){: caption="Document assignment using hashing" caption-side="bottom"}

## How sharding affects database performance
{: #how-does-sharding-affect-performance-}

The number of shards for a database can affect the performance of the database in the following ways:

1. Each document in the database is stored on a single shard. In a partitioned database, all documents sharing a partition key are stored on a single shard. Each shard hosts multiple partitions.

	When you read data, for workloads that read documents by ID and restrict their querying to partition-scoped queries, having more shards enables greater parallelism within the database. The database can retrieve data from a single shard rather than accessing every database shard.

	When you write documents, greater shard counts also tend to improve performance. The database writes data directly to the shards involved. Because database indexes are local to each shard, index building can benefit from extra parallelism.

	Bulk document reads and writes also benefit from larger shard counts because the database can determine the exact shards that the request needs.

2. To respond to a global query request, a database must process the results from all the shards.

    Therefore, having more shards increases the processing demand for global queries. The database retrieves data from all database shards and combines the results before it returns the response to the client. This process currently scales greater than linearly with the number of shards. Avoid global queries in latency-sensitive request paths when a database has more than 16 shards.

## Advanced sharding topics
{: #advanced-sharding-topics}

Changing the number of shards for a database is an advanced topic, so keep the default values unless you have a specific need to change them. The defaults are tuned over time to balance database performance across the considerations that are described in the following sections.

### Selecting a shard count for a database
{: #selecting-a-shard-count-for-a-database}

When you choose a shard count, you balance data volume against the types of requests that an application uses:

- Larger data volumes and document counts benefit from greater numbers of shards.
- Performance of global queries decreases with the number of shards.

To choose a good sharding strategy, consider both the data size and the data access patterns that your application requires. To start calculating an appropriate shard count, first evaluate your expected number of documents and the data volume. Then use the following guidelines:

- Increase the shard count in power-of-two steps: 4, 8, 16, and so on.
- Select a shard count that keeps each shard beneath both 20 GB _and_ 50 million documents for your long-term estimated data needs.

After you estimate the number of shards that your data requires, determine whether your data model allows your data to be in one database or whether you need to spread it over several databases:

- If your data requires 16 or fewer shards, most data models are successful. Single document read/write, partitioned queries, and global queries perform well.
- If your data requires more than 16 shards, evaluate whether your application needs to run global queries in latency-sensitive paths:
	- If the data model naturally supports partitioned queries, use a larger shard count (for example, 32 or 64) in a single database.
	- If the data model requires the ability to run global queries, use several databases with 16 or fewer shards. The application must then merge the query responses from the several databases.

The numbers in these guidelines are derived from observation and experience rather than precise calculation.

Regardless of shard count, both partitioned and global queries must use appropriate indexes and selective queries to avoid significant latency increases as your data set grows. Good indexes allow queries to scan consistent amounts of data, regardless of how large your data grows.
{: tip}

#### Setting shard count when creating a database
{: #setting-shard-count}

You set the number of shards,
`Q`, for a database when you create the database. You can't change the `Q` value later.

To specify the `Q` when you create a database, use the `q` query string parameter.
