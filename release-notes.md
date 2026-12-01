---

copyright:
  years: 2026, 2026
lastupdated: "2026-12-01"

keywords:

subcollection: cloudant-gen2

content-type: release-note

---



{{site.data.keyword.attribute-definition-list}}



# Release notes for {{site.data.keyword.cloudant_short_notm}} Gen 2 service updates
{: #cloudant-gen2-relnotes}

Read the release notes for {{site.data.keyword.cloudant_short_notm}} Gen 2 to learn about the latest features, changes, and fixes, grouped by date and kept for at least three years.
{: shortdesc}

Use these release notes to learn about the latest updates to {{site.data.keyword.cloudant_short_notm}} Gen2 that are grouped by date. Release notes are available for a minimum of three years.

## October 2026
{: #cloudant-oct26}

### 19 October 2026
{: #cloudant-19oct2026}
{: release-note}

### Isolated-Gen2 plan on {{site.data.keyword.cloudant_short_notm}} is now available in {{site.data.keyword.cloud}} VPC regions.

The Isolated-Gen2 plan on {{site.data.keyword.cloudant_short_notm}} is now available in {{site.data.keyword.cloud}} VPC regions. This plan offers more predictable and consistent performance and improved data isolation over Standard plan. It is based on a single-tenancy model, where the underlying compute and storage is exclusively used by that customer, offering hypervisor-level isolation and dedicated storage bandwidth. Hosted on the {{site.data.keyword.cloud}} VPC platform, it offers better network and security controls than its previous-generation platform.
Customers can provision the Isolated-Gen2 plan instances by selecting provisioned throughput (Capacity blocks which includes request class of reads, write and queries) in {{site.data.keyword.cloud}} VPC regions.

## September 2026
{: #cloudant-sep26}

### 30 September 2026
{: #cloudant-30sep2026}
{: release-note}

{{site.data.keyword.cloudant_short_notm}} Gen 2 is now available in all VPC multizone regions.
:  You can now deploy {{site.data.keyword.cloudant_short_notm}} Gen 2 in all supported {{site.data.keyword.cloud}} VPC multizone regions (MZRs). This release adds support for Toronto (ca-tor), Tokyo (jp-tok), Osaka (jp-osa), Mumbai (in-mum) and Sao Paulo (br-sao). For more information, see [Overview of Gen 1 and Gen 2](/docs/cloudant-gen2?topic=cloudant-gen2-overview-gen1-gen2).

### 16 September 2026
{: #cloudant-16sep2026}
{: release-note}

{{site.data.keyword.cloudant_short_notm}} Gen 2 is now available in Madrid, Sydney, London, and Dallas
: {{site.data.keyword.cloudant_short_notm}} Gen 2 is now available in four additional regions: Madrid (eu-es), Sydney (au-syd), London (eu-gb), and Dallas (us-south).

### 14 September 2026
{: #cloudant-sep1426}
{: release-note}

Context-based restrictions (CBR) support
: {{site.data.keyword.cloudant_short_notm}} now supports context-based restrictions (CBR) to give account owners and administrators control over the network locations and cloud services that can access {{site.data.keyword.cloudant_short_notm}} resources. For more information, see [Context-based restrictions](/docs/cloudant-gen2?topic=cloudant-gen2-cbr).

## July 2026
{: #cloudant-jul26}

### 20 July 2026
{: #cloudant-20jul2026}
{: release-note}

{{site.data.keyword.cloudant_short_notm}} Gen 2 is now available in Washington DC
: {{site.data.keyword.cloudant_short_notm}} Gen 2 is now available in Washington DC, in addition to Frankfurt (eu-de). For more information, see [Overview of Gen 1 and Gen 2](/docs/cloudant-gen2?topic=cloudant-gen2-overview-gen1-gen2).

### 6 July 2026
{: #cloudant-06jul2026}
{: release-note}

{{site.data.keyword.cloudant_short_notm}} for {{site.data.keyword.cloud_notm}} now available on Gen2 of {{site.data.keyword.cloud_notm}}

: {{site.data.keyword.cloudant_short_notm}} is now available on Gen 2 of {{site.data.keyword.cloud_notm}} with the Standard Plan. Customers can select a Gen2 location and create a Cloudant instance. This platform offers various benefits over the Gen 1 platform, for example:

    - Private endpoints are now available to securely connect your Cloudant multi-tenant instance. You can still choose to connect with a public endpoint.
    - A new and improved search engine Lucene 10 is introduced, which offers is high-performance search model.
   - IAM authentication is available out of the box.

    Review the product documentation to find out about the latest changes. Take a look at [Overview of Gen 1 (Classic) and Gen 2 (VPC)](/docs/cloudant-gen2?topic=cloudant-gen2-overview-gen1-gen2) and [Getting started](/docs/cloudant-gen2?topic=cloudant-gen2-getting-started-with-cloudant).
