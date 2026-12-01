---

copyright:
  years: 2019, 2026
lastupdated: "2026-12-01"

keywords: databases, indexes, request payload, request timeouts, query, query results

subcollection: cloudant-gen2

---

{{site.data.keyword.attribute-definition-list}}

# {{site.data.keyword.cloudant_short_notm}} limits for databases, indexes, and requests
{: #limits}

Review the limits that apply to {{site.data.keyword.cloudant_short_notm}} databases, indexes, request payload size, timeouts, queries, and instances so that you can plan your apps.
{: shortdesc}

Limits that pertain to the usage of {{site.data.keyword.cloudantfull}} databases are shown in the following tables.

## Databases
{: #databases-overview}

|Description|Limit|
|--|--|
|Database count|200 (default). You can contact {{site.data.keyword.cloudant_short_notm}} support if you need more databases.|
|Database size|Consult the {{site.data.keyword.cloudant_short_notm}} team if your database is likely to exceed 5 TB in size|
|Partition size|10 GB|
{: caption="Limits for databases" caption-side="top"}

## Indexes
{: #indexes-overview}

|Description|Limit|
|--|--|
|Number of global indexes|Unlimited|
|Number of partition indexes|10|
{: caption="Limits for indexes" caption-side="top"}

## Request payload
{: #request-payload-overview}

|Description|Limit|
|--|--|
|Total request body size|64MB|
|Single JSON document size|1 MB|
|Single attachment size|10 MB|
{: caption="Limits for request payload" caption-side="top"}

If you exceed these limits, a [413 response](/docs/apis/cloudant/cloudant-gen2#error-handling){: external} alerts you.

When you replicate, documents or attachments that exceed these
limits don't replicate to the target database. For more information
about how to detect replication errors, see [Replication
errors](/docs/apis/cloudant/cloudant-gen2#getreplicationdocument){: external}.

## Request timeouts
{: #request-timeouts}

|Description|Limit|
|--|--|
|Default|60 seconds|
|`_partition/*` |5 seconds|
{: caption="Limits for request timeouts" caption-side="top"}

## Query
{: #query-results}

|Description|Limit|
|--|--|
|Default|Unlimited|
|`_partition/*`|2000|
|`_search`|200|
|`_find` when using `text` index|200|
{: caption="Limits for query results" caption-side="top"}

## Instances
{: #instances-overview}

|Description|Standard plan|Isolated plan|
|--|--|--|
|Instance storage|Unlimited|16 TB of physical storage|
{: caption="Limits for instances" caption-side="top"}

For more information about plans, see [Plans and provisioning](/docs/cloudant-gen2?topic=cloudant-gen2-plans-and-provisioning#plan-summary). For information about how data storage is billed, see [Usage and charges](/docs/cloudant-gen2?topic=cloudant-gen2-usage-and-charges#data-usage).
