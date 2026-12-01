---

copyright:
  years: 2024, 2026
lastupdated: "2026-12-01"

keywords: cloudant, http api, query, index, MapReduce, search, JSON, scalability, scale, sync, replication, SDK, http

subcollection: cloudant-gen2

---

{{site.data.keyword.attribute-definition-list}}

# What is {{site.data.keyword.cloudant_short_notm}}? A managed JSON document database
{: #what-is-cloudant}

{{site.data.keyword.cloudant_short_notm}} is a managed JSON document database on {{site.data.keyword.cloud_notm}}. Learn about its resilience, serverless scaling, cross-region sync, query options, and API.
{: shortdesc}

{{site.data.keyword.cloudant_short_notm}} is a document database that is available as a Database-as-a-Service (DBaaS) and runs in the {{site.data.keyword.cloud_notm}}. It stores JSON documents securely, flexibly, and with high availability for always-on applications.

{{site.data.keyword.cloudant_short_notm}} is built on the open-source database [Apache CouchDB](https://couchdb.apache.org/){: external}. It has a compatible API and replication protocol, and runs as a service. You don't need to manage servers, networking, load balancing, database upgrades, or database tuning. You consume the service over an HTTPS API, and you're charged by transactional usage and data storage.

## Benefits of choosing {{site.data.keyword.cloudant_short_notm}}
{: #benefits}

### Application resilience
{: #application-resilience}

{{site.data.keyword.cloudant_short_notm}} is designed for the needs of applications that require the highest levels of resilience:

- Data remains readable and writable during zone outages with no action needed from you.
- You can set up multi-region, active-active databases by using {{site.data.keyword.cloudant_short_notm}} replication. You can send reads and writes to any region at any time, so you can switch to available regions seamlessly.
- IBM carries out all database upgrades, security patching, and hardware maintenance with zero downtime. There are no maintenance windows.

### Serverless
{: #serverless}

With {{site.data.keyword.cloudant_short_notm}}, you have no servers to manage, no disks to scale, and no software to maintain. Instead, you manage your performance and costs by using pay-as-you-go pricing based on transactional usage and data storage. You access data through an always-on HTTPS API.

{{site.data.keyword.cloudant_short_notm}} is designed to scale. You can scale to very large instances on multi-tenant  plans, which can store terabytes of data. {{site.data.keyword.cloudant_short_notm}} has linear billing that is proportional to the volume of data stored and the requested read, write, and query throughput per second. An {{site.data.keyword.cloudant_short_notm}} instance can have multiple databases, and each database can store billions of documents.

You can scale paid plans up in the {{site.data.keyword.cloudant_short_notm}} web UI or API to meet expected demand, or scale them down during quiet times.

### Cross-region sync
{: #cross-region-sync}

By using cross-region database syncing, you can ensure that your applications remain online during complete regional outages. You can synchronize data between many regions, which increases resilience further.

{{site.data.keyword.cloudant_short_notm}} [replication](/docs/cloudant-gen2?topic=cloudant-gen2-replication-guide) writes changes between two or more {{site.data.keyword.cloudant_short_notm}} databases bidirectionally. The databases can be in the same instance or in a different instance, perhaps in another region or in another account. You can synchronize data globally, and applications can write to their nearest copy of the data.

You can use cross-region replication for disaster recovery, to retain a geographically separated data backup, or to have a writable copy of data near your users for low-latency reads and writes. For more information, see [cross-region topologies](https://blog.cloudant.com/2017/11/07/Cloudant-replication-topologies.html){: external}.

### Flexibility
{: #flexibility}

Unlike a [relational database](https://www.ibm.com/think/topics/relational-databases), {{site.data.keyword.cloudant_short_notm}} supports flexible, schema-free JSON document storage. Applications can store objects as JSON in the database, and can later change the data model without costly database schema changes or migrations.

{{site.data.keyword.cloudant_short_notm}} has several querying options:

- Retrieving individual documents efficiently by using the primary `_id` field of the document.
- [Views](/docs/cloudant-gen2?topic=cloudant-gen2-creating-views-mapreduce) for data querying and aggregation by using keys that you define, built from values inside the document bodies.
- [Apache Lucene-based search indexes](/docs/cloudant-gen2?topic=cloudant-gen2-cloudant-search) for language-aware free text matching, or queries on one or more indexed fields.
- [{{site.data.keyword.cloudant_short_notm}} Query](/docs/cloudant-gen2?topic=cloudant-gen2-cloudant-query-performance-guide), a MongoDB-like declarative query language that sits atop views, search indexes and the primary index to provide a higher-level API.

### HTTPS API, Dashboard, and SDKs
{: #http-api-dashboard-and-sdks}

The {{site.data.keyword.cloudant_short_notm}} [HTTPS API](/docs/apis/cloudant/cloudant-gen2#intro) integrates with web applications and microservices, and provides access from virtually any programming language or environment. The {{site.data.keyword.cloudant_short_notm}} [web UI](/docs/cloudant-gen2?topic=cloudant-gen2-navigate-the-dashboard) helps you manage an instance, its databases, indexes, documents, replications, and more.

{{site.data.keyword.cloudant_short_notm}} provides SDKs that help your application interact with databases in [Node.js](https://github.com/IBM/cloudant-node-sdk){: external}, [Java](https://github.com/IBM/cloudant-java-sdk){: external}, [Python](https://github.com/IBM/cloudant-python-sdk){: external}, and [Go](https://github.com/IBM/cloudant-go-sdk){: external}.

The {{site.data.keyword.cloudant_short_notm}} SDKs transparently interact with the {{site.data.keyword.cloud_notm}} Identity and Access Management (IAM) service to provide access control to the {{site.data.keyword.cloudant_short_notm}} instance at a database level.
