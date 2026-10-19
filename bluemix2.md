---

copyright:
  years: 2015, 2026
lastupdated: "2026-10-15"

keywords: standard plan, isolated plan, request class, provisioned throughput capacity, consumption, capacity, monitor usage, data usage, size limits, locations, tenancy, authentication methods, high availability, disaster recovery, backup, support

subcollection: cloudant-gen2

---

{{site.data.keyword.attribute-definition-list}}

# Plans and provisioning
{: #plans-and-provisioning}

{{site.data.keyword.cloudantfull}}'s Standard & Isolated plans allow you to scale your
application to meet your needs. API capacity can be scaled up and down to meet your application's needs, and disk usage is billed based on the amount of data stored.

## Plans
{: #plans}

The available plan for {{site.data.keyword.cloudantfull}} is:

- **Standard Plan** – API usage for read, write and query operations is billed on the provisioned capacity configured for your {{site.data.keyword.cloudant_short_notm}} instance, where the capacity is number of blocks between `1` and `100` (each block containing 100 reads, 50 writes and 5 queries per second).
- **Isolated Plan** – Same as Standard Plan, but provisioned in a single-tenant environment with compute, storage and IOPS dedicated to a single Cloudant instance. Capacity blocks of `40`, `60`, `80`, and `100` are available.

For both plans, storage is billed on the amount of data used to store primary JSON data and any secondary indexes, with the first 20GB free.

Refer to the {{site.data.keyword.cloud_notm}} Cost Estimator in the dashboard for charges at different capacities and currencies, and the [Usage and charges](/docs/cloudant-gen2?topic=cloudant-gen2-usage-and-charges){: external} information for examples to estimate costs.

### Plan summary
{: #plan-summary}

| Feature                          | **Standard Plan**                                      | **Isolated Plan**                                      |
|----------------------------------|--------------------------------------------------------|--------------------------------------------------------|
| **Cost**                         | Provisioning capacity + storage                        | Provisioning capacity + storage                        |
| **Use-case**                     | Development and production workloads requiring optimum compute performance and data isolation.                   | Production workloads requiring predictable compute performance and enhanced data isolation.                   |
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

Refer to [Usage and charges](/docs/cloudant-gen2?topic=cloudant-gen2-usage-and-charges){: external}
for more details on data storage and provisioned throughput capacity, including
how to estimate costs for both plans.
{: tip}

Ready to get started? [Provision an instance today](/docs/cloudant-gen2?topic=cloudant-gen2-getting-started-with-cloudant).

## Locations and tenancy
{: #locations-and-tenancy}

The Standard plan is deployed on multi-tenant environments. The Isolated plan is deployed on single-tenant environments. As part of your plan selection, you can choose from the following {{site.data.keyword.cloud_notm}} locations:

- Dallas (us-south)
- Frankfurt (eu-de)
- London (eu-gb)
- Madrid (eu-es)
- Sydney (au-syd)
- Washington DC (us-east)

Please refer to [IBM Cloud regions and data centers for high availability](/docs/overview?topic=overview-locations) page for more information on the configuration of the data centers in each location.

&Dagger;All {{site.data.keyword.cloudant_short_notm}} instances that are deployed from the
{{site.data.keyword.cloud_notm}} Frankfurt region
are deployed into EU-managed environments. Any {{site.data.keyword.cloudant_short_notm}}
account or API key that is generated
outside an EU-managed environment can't be granted access to an EU-managed
{{site.data.keyword.cloudant_short_notm}} instance. For more information, see [Enabling the EU Supported setting](/docs/account?topic=account-eu-supported) for your {{site.data.keyword.cloud_notm}} account.

## High availability, disaster recovery, and backup in a data center
{: #high-availability-disaster-recovery-and-backup-in-a-data-center}

To provide high availability (HA) and disaster recovery (DR) within a data center, all data is
stored in triplicate across three separate zones in a region. You can provision
accounts in multiple regions, then use continuous data replication to provide HA/DR across georgrahic areas. {{site.data.keyword.cloudant_short_notm}} data isn't automatically backed up, but supported tools are provided to handle backups. Review the
[Disaster recovery and backup guide](/docs/cloudant-gen2?topic=cloudant-gen2-disaster-recovery-and-backup)
to explore all HA, DR, and backup considerations to meet your application requirements.
