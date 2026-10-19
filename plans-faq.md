---

copyright:
  years: 2026
lastupdated: "2026-10-19"

keywords: read, write, global query, throughput, operation type, event, reject request, retry, provision, capacity, provision throughput capacity calculated, plan details, plan, Standard, Isolated, Gen2

subcollection: cloudant-gen2

---

{{site.data.keyword.attribute-definition-list}}

# Plan FAQ
{: #faq-plan}
{: faq}
{: support}

{{site.data.keyword.cloudantfull}} offers various plan types for selection based on your use-case.
{: shortdesc}

## What are the plans offered on {{site.data.keyword.cloudantfull}} Gen2?
{: #plans-offered}
{: faq}

{{site.data.keyword.cloudant_short_notm}} offers two plans, i.e. Standard-Gen2 and Isolated-Gen2.

## How is Isolated-Gen2 plan different than Standard-Gen2 plan?
{: #isolated-vs-standard}
{: faq}
Isolated-Gen2 plan is single-tenant, while Standard-Gen2 plan is multi-tenant. The compute and storage resources of Standard-Gen2 plan is shared with other customer instances of {{site.data.keyword.cloudant_short_notm}}, whereas the compute and storage resources of the Isolated plan is used only for one customer instance. Details about the plan difference is listed here (/docs/cloudant-gen2?topic=cloudant-gen2-plans-and-provisioning){: external}.

## How do I provision an Isolated-Gen2 instance of {{site.data.keyword.cloudant_short_notm}}?
{: #provision-isolated}
{: faq}
Isolated-Gen2 plan is available in {{site.data.keyword.cloud_notm}} VPC regions only. Customers can go to {{site.data.keyword.cloudant_short_notm}} tile from {{site.data.keyword.cloud_notm}} Catalog and select a VPC region. Isolated-Gen2 plan will be available under Plan section for selection. After filling the instance details, customer can click on Create. An Isolated-Gen2 instance of {{site.data.keyword.cloudant_short_notm}} will be successfully created within few minutes.

## What configuraitons of provisioned-thoughput(/docs/cloudant-gen2?topic=cloudant-gen2-faq-provisioned-throughput-capacity-model) can I select?
{: #througput-config}
{: faq}
Standard-Gen2 plans provides granular choices to select between 1 and 100. Isolated-Gen2 plan provides fixed choices of 40, 60, 80 and 100 capacity blocks. 

## Can I select other throughput configurations of Isolated-Gen2 plan that listed above?
{: #throughput-isolated}
{: faq}
Customer can choose only between 40, 60, 80 and 100 capacity blocks for Isolated-Gen2 plan. This plan is recommended to run production workloads that require a consistent & predictable performance.

## What are the benefits of the Isolated-Gen2 plan over Standard-Gen2 plan?
{: #isolated-benefits}
{: faq}
- Predictable performance as the throughput is available and usable by one customer only
- No impact on your instance from expensive or blocking queries run by other customers
- Improved data isolation
- Improved throughout isolation
- Improved security & compliance

## Can I create multiple databases on a {{site.data.keyword.cloudant_short_notm}} Isolated-Gen2 instance? How will be throughput managed?
{: #isolated-databases}
{: faq}
Yes. A customer can create up to 200 databases in a {{site.data.keyword.cloudant_short_notm}} Isolated-Gen2 plan instance. However, it must be noted that the cluster throughput will be shared among these databases. It will be customer’s responsibility to ensure that their workloads across their databases in an instance are optimized.

## Can I change my instance from a Standard-Gen2 plan to an Isolated-Gen2 plan?
{: #plan-switch}
{: faq}
No, changing plans is not supported. It is advised to select your plan carefully at the time of the instance creation. Customers can use 'Cloudant Replication' to copy their data from a Standard-Gen2 instance to a newly-created Isolated-Gen2 instance. Read more about Cloudant Replication(/docs/cloudant-gen2?topic=cloudant-gen2-replication-guide).

