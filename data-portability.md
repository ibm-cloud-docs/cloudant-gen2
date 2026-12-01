---

copyright:
  years: 2026
lastupdated: "2026-12-01"

keywords: replication, export, data portability, backup, migrate, couchbackup, dora

subcollection: cloudant-gen2

---

{{site.data.keyword.attribute-definition-list}}


# Understanding data portability for {{site.data.keyword.cloudant_short_notm}}
{: #data-portability}

Understand how to export your {{site.data.keyword.cloudant_short_notm}} data by using replication or CouchBackup, which formats the exports use, and who owns the exported data.
{: shortdesc}

Data portability involves a set of tools and procedures that you can use to export data that is stored in {{site.data.keyword.cloudant_short_notm}} to data stores that are hosted elsewhere. The procedures export data by using replication or backups. The exports include the design documents that generate indexes.

## Responsibilities
{: #data-portability-responsibilities}

{{site.data.keyword.cloud_notm}} services provide interfaces and instructions to help you copy and store your service content, including the related configuration, in a location that you select.

You are responsible for using the exported data and configuration to port to other infrastructures.

This responsibility can involve:

- Planning and setting up alternate infrastructure on different cloud providers or on-premises software that offers capabilities similar to the {{site.data.keyword.cloud_notm}} services.
- Planning and porting the required application code to the alternate infrastructure, including adapting your application code and deployment automation.
- Converting the exported data and configuration to the format that the alternate infrastructure and adapted applications require.

For more information about your responsibilities when using {{site.data.keyword.cloudant_short_notm}}, see [Shared responsibilities for {{site.data.keyword.cloudant_short_notm}}](/docs/cloudant-gen2?topic=cloudant-gen2-cloudant-responsibilities).

## Data export procedures
{: #data-portability-procedures}

{{site.data.keyword.cloudant_short_notm}} provides mechanisms to export data that you upload, store, and process by using the service.

### CouchBackup
{: #option-2-couchbackup}

If the target data store isn't compatible with Apache CouchDB, {{site.data.keyword.cloudant_short_notm}} provides a supported tool
for backing up data called CouchBackup. For information about using CouchBackup, see [{{site.data.keyword.cloudant_short_notm}} backup and recovery](/docs/cloudant-gen2?topic=cloudant-gen2-ibm-cloudant-backup-and-recovery) and the [GitHub `README` file](https://github.com/IBM/couchbackup/blob/main/README.md){: external}.

## Exported data formats
{: #data-portability-data-formats}

Data that you export by replication to a data store that is compatible with Apache CouchDB writes directly to the target data store. When you export by using CouchBackup, the file format is as follows.

### Backup file
{: #couchbackup-file}

A CouchBackup backup file is in JSON lines format. For full details, see [What's in a backup file?](https://github.com/IBM/couchbackup/blob/main/README.md#whats-in-a-backup-file){: external} in the
GitHub `README` file.

## Data ownership
{: #data-ownership}

All exported data is classified as customer content. Therefore, the full customer ownership and licensing rights that are stated in the [IBM Client Relationship Agreement](https://ibm.com/terms/?id=z126-6548){: external} apply.
