---

copyright:
  years: 2020, 2026
lastupdated: "2026-12-01"

keywords: public isolation, compute isolation, cloudant architecture, workload isolation, byok

---

{{site.data.keyword.attribute-definition-list}}

# {{site.data.keyword.cloudant_short_notm}} architecture and workload isolation models
{: #compute-isolation}

Review a sample {{site.data.keyword.cloudant_short_notm}} architecture, learn about the isolation models, and choose the solution that best meets the requirements of your workloads.
{: shortdesc}

Review the following sample architecture for {{site.data.keyword.cloudantfull}}, and learn more about different isolation levels. After that, you can choose the solution that best meets the requirements of the workloads that you want to run in the cloud.

## {{site.data.keyword.cloudant_short_notm}} isolation models and architecture
{: #isolation-models-architecture}

{{site.data.keyword.cloudant_short_notm}} is a multi-tenant-capable database system with mechanisms in place to distribute any shared resources like CPU or I/O fairly among the active tenants. {{site.data.keyword.cloudant_short_notm}} instances are isolated from each other for access control, meaning that it is not possible to read or write data in one instance from another.

Workload isolation is an important consideration for many customers. To select the best {{site.data.keyword.cloudant_short_notm}} plan choice for your workload isolation requirements, see the following architectural information:

1.  Standard plan in a multi-tenant environment, which offers excellent isolation.

2.  Isolated plan provisioned in a single-tenant environment, which offers improved isolation over Standard.

### Standard
{: #standard}

The Standard plan is provisioned onto large, shared {{site.data.keyword.cloudant_short_notm}} database deployments where customers share compute and storage resource. The Standard plan applies provisioned throughput rate-limiting, along with other resource and access isolation mechanisms within the database layer itself. Together, these provide strong security guarantees alongside robust resource separation within the shared environment.

Disk encryption is used to provide encryption at rest by using an {{site.data.keyword.IBM_notm}} owned and managed encryption key. Customer data resides in different files on disk.

### Isolated
{: #isolated}

An Isolated instance offers improved storage and compute isolation for your most valuable data. After an Isolated instance is provisioned, it runs on its own dedicated environment with exclusive access to compute and storage resources, providing additional isolation from other customers' workloads.
