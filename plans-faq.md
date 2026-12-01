---

copyright:
  years: 2026, 2026
lastupdated: "2026-12-01"

keywords: read, write, global query, throughput, operation type, event, reject request, retry, provision, capacity, provision throughput capacity calculated, plan details, plan, Standard, Isolated, Gen2

subcollection: cloudant-gen2

---

{{site.data.keyword.attribute-definition-list}}

# {{site.data.keyword.cloudant_short_notm}} plans FAQ: Standard-Gen2 and Isolated-Gen2
{: #faq-plan}
{: faq}
{: support}

Get answers about {{site.data.keyword.cloudant_short_notm}} Standard-Gen2 and Isolated-Gen2 plans, including how to provision an instance, select throughput, and switch between plans.
{: shortdesc}

{{site.data.keyword.cloudantfull}} offers various plan types that you can select based on your use case.

## What are the plans offered on {{site.data.keyword.cloudantfull}} Gen2?
{: #plans-offered}
{: faq}

{{site.data.keyword.cloudant_short_notm}} offers two plans: Standard-Gen2 and Isolated-Gen2.

## How is Isolated-Gen2 plan different than Standard-Gen2 plan?
{: #isolated-vs-standard}
{: faq}

The Isolated-Gen2 plan is single-tenant, and the Standard-Gen2 plan is multi-tenant. The Standard-Gen2 plan shares compute and storage resources with other {{site.data.keyword.cloudant_short_notm}} instances. The Isolated-Gen2 plan uses compute and storage resources for only one instance. For more information about the differences between the plans, see [Plans and provisioning](/docs/cloudant-gen2?topic=cloudant-gen2-plans-and-provisioning).

## How do I provision an Isolated-Gen2 instance of {{site.data.keyword.cloudant_short_notm}}?
{: #provision-isolated}
{: faq}

The Isolated-Gen2 plan is available in {{site.data.keyword.cloud_notm}} VPC regions only. To provision an instance, complete the following steps:

1. In the {{site.data.keyword.cloud_notm}} catalog, go to the {{site.data.keyword.cloudant_short_notm}} tile.
2. Select a VPC region.
3. In the **Plan** section, select the Isolated-Gen2 plan.
4. Enter the instance details and click **Create**.

{{site.data.keyword.cloudant_short_notm}} creates the Isolated-Gen2 instance within a few minutes.

## What configurations of provisioned throughput can I select?
{: #througput-config}
{: faq}

The Standard-Gen2 plan provides granular choices between 1 and 100 capacity blocks. The Isolated-Gen2 plan provides fixed choices of 40, 60, 80, and 100 capacity blocks. For more information, see [Provisioned throughput capacity model FAQ](/docs/cloudant-gen2?topic=cloudant-gen2-faq-provisioned-throughput-capacity-model).

## Can I select other throughput configurations of the Isolated-Gen2 plan?
{: #throughput-isolated}
{: faq}

No. For the Isolated-Gen2 plan, you can choose only 40, 60, 80, or 100 capacity blocks. Use this plan to run production workloads that require consistent and predictable performance.

## What are the benefits of the Isolated-Gen2 plan over Standard-Gen2 plan?
{: #isolated-benefits}
{: faq}

The Isolated-Gen2 plan offers the following benefits:

- No impact on your instance from expensive or blocking queries that other customers run
- Improved data isolation
- Improved throughput isolation
- Improved security and compliance

## Can I create multiple databases on a {{site.data.keyword.cloudant_short_notm}} Isolated-Gen2 instance? How is throughput managed?
{: #isolated-databases}
{: faq}

Yes. You can create up to 200 databases in a {{site.data.keyword.cloudant_short_notm}} Isolated-Gen2 plan instance. However, the databases share the cluster throughput. You are responsible for optimizing the workloads across the databases in your instance.

## Can I change my instance from a Standard-Gen2 plan to an Isolated-Gen2 plan?
{: #plan-switch}
{: faq}

No, changing plans isn't supported. Select your plan carefully when you create the instance. You can use replication to copy your data from a Standard-Gen2 instance to a newly created Isolated-Gen2 instance. For more information, see [What is replication?](/docs/cloudant-gen2?topic=cloudant-gen2-replication-guide).
