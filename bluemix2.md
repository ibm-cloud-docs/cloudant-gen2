---

copyright:
  years: 2015, 2026
lastupdated: "2026-12-01"

keywords: standard plan, isolated plan, request class, provisioned throughput capacity, consumption, capacity, monitor usage, data usage, size limits, locations, tenancy, authentication methods, high availability, disaster recovery, backup, support

subcollection: cloudant-gen2

---

{{site.data.keyword.attribute-definition-list}}

# {{site.data.keyword.cloudant_short_notm}} plans: Standard, Isolated, and provisioning
{: #plans-and-provisioning}

Compare {{site.data.keyword.cloudant_short_notm}} Standard and Isolated plans, review locations and tenancy, and learn how capacity and storage are billed so that you can pick a plan.
{: shortdesc}

{{site.data.keyword.cloudantfull}} Standard and Isolated plans allow you to scale your
application to meet your needs. You can scale API capacity up and down, and disk usage is billed based on the amount of data stored.

## Plans
{: #plans}

The following plans are available for {{site.data.keyword.cloudantfull}}:

Standard plan
:   Billing for API usage for read, write, and query operations is based on the provisioned capacity that is configured for your {{site.data.keyword.cloudant_short_notm}} instance. The capacity is a number of blocks between `1` and `100`. Each block contains 100 reads, 50 writes, and 5 queries per second.

Isolated plan
:   The same as the Standard plan, but provisioned in a single-tenant environment with compute, storage, and IOPS dedicated to a single {{site.data.keyword.cloudant_short_notm}} instance. Capacity blocks of `40`, `60`, `80`, and `100` are available.

For both plans, storage is billed on the amount of data that is used to store primary JSON data and any secondary indexes. The first 20 GB are free.

For charges at different capacities and currencies, see the {{site.data.keyword.cloud_notm}} Cost Estimator in the dashboard. For examples to estimate costs, see [Usage and charges](/docs/cloudant-gen2?topic=cloudant-gen2-usage-and-charges).

### Plan summary
{: #plan-summary}

| Feature                          | **Standard Plan**                                      | **Isolated Plan**                                      |
|----------------------------------|--------------------------------------------------------|--------------------------------------------------------|
| **Cost**                         | Provisioning capacity + storage                        | Provisioning capacity + storage                        |
| **Use case**                     | Development and production workloads requiring optimum compute performance and data isolation.                   | Production workloads requiring predictable compute performance and enhanced data isolation.                   |
| **Throughput capacity**          | Starts at 100 reads/sec, 50 writes/sec, 5 global queries/sec; scalable in [provisioned throughput capacity units](/docs/cloudant-gen2?topic=cloudant-gen2-usage-and-charges#provisioned-throughput-capacity-units)       | Starts at 4000 reads/sec, 2000 writes/sec, 200 global queries/sec; available in capacity blocks of `40`, `60`, `80`, and `100`       |
| **Throughput scaling**           | Throughput scalable via UI or API                      | Throughput scalable via UI or API                      |
| **Included storage**             | 20GB                                                   | 20GB                                                   |
| **Extra storage**                | Charged per extra GB                                   | Charged per extra GB                                   |
| **Instance limit**               | Unlimited                                              | 16 TB of physical storage                              |
| **Included features**            | All {{site.data.keyword.cloudant_short_notm}} features | All {{site.data.keyword.cloudant_short_notm}} features |
| **Tenancy**                      | Multi-tenant                                           | Single-tenant                                          |
| **Billing frequency**            | Hourly, prorated                                       | Hourly, prorated                                       |
| **Upgrade path**                 | Can scale up/down anytime                              | Can scale up/down anytime                              |
{: caption="Summary of {{site.data.keyword.cloudantfull}} Standard and Isolated plans" caption-side="bottom"}

For more details about data storage and provisioned throughput capacity, including
how to estimate costs for both plans, see [Usage and charges](/docs/cloudant-gen2?topic=cloudant-gen2-usage-and-charges).
{: tip}

To get started, see [Getting started with {{site.data.keyword.cloudant_short_notm}}](/docs/cloudant-gen2?topic=cloudant-gen2-getting-started-with-cloudant).

## Locations and tenancy
{: #locations-and-tenancy}

The Standard plan is deployed on multi-tenant environments. The Isolated plan is deployed on single-tenant environments. As part of your plan selection, you can choose from the following {{site.data.keyword.cloud_notm}} locations:

- Dallas (us-south)
- Frankfurt (eu-de)
- London (eu-gb)
- Madrid (eu-es)
- Sydney (au-syd)
- Washington DC (us-east)

For more information about the configuration of the data centers in each location, see [{{site.data.keyword.cloud_notm}} regions and data centers for high availability](/docs/overview?topic=overview-locations).

&Dagger;All {{site.data.keyword.cloudant_short_notm}} instances that are deployed from the
{{site.data.keyword.cloud_notm}} Frankfurt region
are deployed into EU-managed environments. Any {{site.data.keyword.cloudant_short_notm}}
account or API key that is generated
outside an EU-managed environment can't be granted access to an EU-managed
{{site.data.keyword.cloudant_short_notm}} instance. For more information, see [Enabling the EU Supported setting](/docs/account?topic=account-eu-supported) for your {{site.data.keyword.cloud_notm}} account.

## High availability, disaster recovery, and backup in a data center
{: #high-availability-disaster-recovery-and-backup-in-a-data-center}

To provide high availability (HA) and disaster recovery (DR) within a data center, {{site.data.keyword.cloudant_short_notm}} stores all data in triplicate across three separate zones in a region. You can provision
accounts in multiple regions, and then use continuous data replication to provide HA and DR across geographic areas. {{site.data.keyword.cloudant_short_notm}} doesn't automatically back up your data, but it provides supported tools to handle backups. For all HA, DR, and backup considerations to meet your application requirements, see the
[Disaster recovery and backup guide](/docs/cloudant-gen2?topic=cloudant-gen2-disaster-recovery-and-backup).
