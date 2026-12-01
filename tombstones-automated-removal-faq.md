---

copyright:
  years: 2026
lastupdated: "2026-12-01"

keywords: tombstone, delete

subcollection: cloudant-gen2

---

{{site.data.keyword.attribute-definition-list}}

# Automatic cleanup of deleted documents (tombstones)
{: #faq-enabling-automatic-removal-of-document-tombstones}
{: faq}
{: support}

Learn how {{site.data.keyword.cloudant_short_notm}} removes tombstone metadata for deleted documents after 90 days, when the change starts, and how it affects replication and audits.
{: shortdesc}

{{site.data.keyword.cloudant_short_notm}} now removes retained internal metadata about deleted documents (called tombstones) after 90 days to improve the performance of index building, replication, and changes feed followers.

## What is {{site.data.keyword.cloudant_short_notm}} changing?
{: #what-is-cloudant-changing}
{: faq}

Deleted documents in {{site.data.keyword.cloudant_short_notm}} leave behind a small data structure that is known as a "tombstone". The tombstone marks the place where the document previously existed. Replication uses the tombstone information to replicate details of deleted documents. The information serves no other purpose.

Previous versions of {{site.data.keyword.cloudant_short_notm}} retained tombstone data forever.

Retaining this metadata indefinitely can affect performance when the number of tombstones greatly exceeds the number of live documents in a single database. This change removes that problem.

{{site.data.keyword.cloudant_short_notm}} now guarantees that deleted document metadata remains for a minimum of **90 days**. After that time, {{site.data.keyword.cloudant_short_notm}} completely removes the metadata. The timing of removal isn't exact. Removal might take place a few days after the 90-day cutoff.

Most likely impact
:   Replications and `_changes` consumers that are offline for more than 90 days permanently miss some deletes. For more guidance on mitigating this impact, continue reading.

## What is the roll-out schedule?
{: #roll-out-schedule}
{: faq}

{{site.data.keyword.cloudant_short_notm}} begins automatic cleanup in the second half of 2026.

After the feature is enabled, {{site.data.keyword.cloudant_short_notm}} starts to remove all metadata for documents that were fully deleted more than 90 days ago. To avoid excessive resource use, {{site.data.keyword.cloudant_short_notm}} throttles the removal speed. The initial cleanup takes several weeks to complete before the system enters a steady state.

## What documents does the change affect?
{: #what-documents-are-affected}
{: faq}

Only metadata about _fully deleted_ documents will be removed.

A document is _fully deleted_ if a `GET` request for the document returns `404`.

For most users, this simple rule suffices. The following information describes how it works for advanced cases that involve conflicts.

Documents can have multiple internal branches due to replication conflicts. During [conflict resolution](/docs/cloudant-gen2?topic=cloudant-gen2-conflicts#how-to-resolve-conflicts), each deleted branch is marked with _tombstones_, leaving a single _live_ branch.

The precise definition for advanced users is that a document is _fully deleted_ only when no live branches remain.

## When does the 90-day retention period start?
{: #when-does-retention-period-start}
{: faq}

The retention period is measured from the HTTP `DELETE` operation that removes the last live branch of a document. When no conflicts exist, documents have a single branch.

For documents with multiple branches or conflicts, the retention period starts from the write that removes the last live branch, which makes the document fully deleted. Conflict resolution that leaves at least one live branch does **not** start the retention period. The timer begins only when all branches are deleted.

## How long after 90 days does removal occur?
{: #how-long-after-90-days}
{: faq}

Typically, {{site.data.keyword.cloudant_short_notm}} removes the metadata between one and seven days after the 90-day cutoff.

## Can I opt out?
{: #can-customers-opt-out}
{: faq}

You can't opt out of this automatic cleanup.

## How does this affect audit and compliance needs?
{: #audit-and-compliance}
{: faq}

If you rely on tombstones to record the deletion of data, use the {{site.data.keyword.cloudant_short_notm}} [audit log capabilities](/docs/cloudant-gen2?topic=cloudant-gen2-audit-logging) to record this information instead. You must configure audit logs to emit **Data events**, which isn't the default configuration.

## What are tombstones?
{: #what-are-tombstones}
{: faq}

Tombstones are small pieces of metadata that mark branches in the {{site.data.keyword.cloudant_short_notm}} internal document tree as deleted. A tombstone is a special document revision that exists at the end of the branch and contains no data. Tombstones take up less than 100 bytes of storage space.

The cleanup process completely removes these tombstone document revisions and all other metadata that {{site.data.keyword.cloudant_short_notm}} stores about the document.

Although it is discouraged, the {{site.data.keyword.cloudant_short_notm}} API does allow you to store data in deleted documents. The cleanup process also removes this data. For more information about how to mitigate this problem if you are affected, see [How does this affect customers that store data in tombstones?](#impact-on-data-in-tombstones).

## Why is {{site.data.keyword.cloudant_short_notm}} starting to automatically remove tombstones?
{: #why-remove-tombstones}
{: faq}

{{site.data.keyword.cloudant_short_notm}} databases with a high level of document turnover can suffer from performance impacts when the number of deletions becomes sufficiently high.

Most customers don't need to know about tombstones. Tombstones replicate deletes between databases behind the scenes, and in most cases you don't need to manage them.

You need to know about tombstones only when they cause issues with a database. These issues occur when tombstones build up, sometimes over many years, until they become a problem.

This problem affects only a small number of customers. Previously, the only way to fix the problem was to create a new database and use filtered replication to copy only live documents to the new database.

## When do tombstones become a problem for databases?
{: #when-do-tombstones-become-a-problem}
{: faq}

Tombstones are very small documents, so a large number of them is needed to cause problems. They start to become a problem when your database contains tens or hundreds of millions of tombstones.

## Potential customer impacts
{: #potential-customer-impacts}
{: faq}

This change might affect the following three scenarios:

1. Replications that are often offline for extended periods.
1. Applications following `_changes` that are often offline for extended periods.
1. Applications that use specific APIs to store information in deleted documents (a very unusual pattern).

### How does this affect replications?
{: #impact-on-replications}
{: faq}

Because the metadata records the deletion event, after it is removed the deletion event is no longer stored in the database.

For replications, if a replication resumes after the metadata is removed, the replication never learns of the delete. The delete isn't replicated.

If you must see all deletes, which is almost always the case, run replications more often than every 90 days. This frequency ensures that they process all changes and record a new checkpoint document to resume from that is less than 90 days old.

### How does this affect applications using `_changes` for change data capture?
{: #impact-on-changes-followers}
{: faq}

Similar to replications, if a changes follower resumes after the retained deletion metadata is removed (that is, after 90 days plus the removal window), the change data capture application never sees that delete.

If you must see all deletes, make sure that applications that use `_changes` read and process changes more often than every 90 days. The applications must also store their updated `_changes` sequence value more often than every 90 days.

Consider setting up alerts for extended outages that might cross the retention threshold.

### How does this affect customers that store data in tombstones?
{: #impact-on-data-in-tombstones}
{: faq}

No known customers use {{site.data.keyword.cloudant_short_notm}} in the way that is described in this section. This scenario is listed for completeness.

The safe way to delete {{site.data.keyword.cloudant_short_notm}} documents is by using the HTTP `DELETE` verb. However, by using specific API calls, you can store data in tombstone document revisions. Common APIs can't retrieve these documents, but you can retrieve them if you know their ID and revision ID. This usage is strongly discouraged and is rare.

**The cleanup process also removes fully deleted documents that have user data added to tombstone records, and the data is lost.**

If you use this approach and want to retain the data that is currently in tombstone revisions, complete the following steps:

1. Update your data model to use a _soft-delete_ approach. You can use one of the following methods:
    - Use a user field in the document, such as `deleted` rather than the reserved `_deleted`, to indicate that the document is deleted. Typically, you remove all normal data fields from these soft-delete documents and record deletion metadata instead, such as the delete timestamp and reason.
    - Use a separate database for "deleted" documents. Remove the normal data fields and include only your own deletion metadata, such as the deletion timestamp.
1. Run a migration process to retrieve all deleted documents, extract your data from the tombstone record, and create a new, soft-deleted document to store the data.
1. Update all indexes to exclude soft-deleted documents.
    - Views and Search indexes can use guards in JavaScript indexing functions.
    - {{site.data.keyword.cloudant_short_notm}} Query indexes can use partial indexes.

## Advanced concerns
{: #advanced-concerns}
{: faq}

### If a document is deleted and later re-created with the same ID, what happens?
{: #deleted-and-recreated-document}
{: faq}

Internally, creating a new version of a deleted document is an update to the old document. In this case, the 90-day timer is reset, and the tombstone metadata for the "old" version of the document is kept.

### Will the tombstone removal process affect database performance?
{: #impact-on-database-performance}
{: faq}

{{site.data.keyword.cloudant_short_notm}} completed extensive testing to validate that cleanup processing doesn't affect database performance. Cleanup is a continuous process that doesn't result in spikes of activity.

### Will tombstone removal affect data storage bills?
{: #impact-on-storage-bills}
{: faq}

You might see small reductions in storage bills. Deletion metadata uses only a few bytes. Unless a database contains many millions of deleted documents, the reclaimed space is very small.

### How can I monitor tombstone removal?
{: #monitoring-tombstone-removal}
{: faq}

The `doc_del_count` field that is returned when you [retrieve information about a database](/docs/apis/cloudant/cloudant-gen2#getdatabaseinformation){: external} decreases as the cleanup process removes the deleted document metadata.

### Does this affect indexes (views, search, {{site.data.keyword.cloudant_short_notm}} Query)?
{: #impact-on-indexes}
{: faq}

The behavior of indexes doesn't change.

Fully deleted documents don't appear in indexes. The removal process ensures that all indexes are up to date before it cleans up deletion metadata for each document.

### Are design documents and other system documents treated the same?
{: #design-and-system-documents}
{: faq}

Certain data resides in special documents in {{site.data.keyword.cloudant_short_notm}}:

- The removal process applies to `_design` documents if they are fully deleted.
- The removal process doesn't apply to `_local` documents.

The following items can appear to be documents but aren't, so the removal process doesn't affect them:

- `_security` objects and properties.

### Will APIs expose cleanup status or removal timing?
{: #apis-for-cleanup-status}
{: faq}

{{site.data.keyword.cloudant_short_notm}} doesn't currently plan to provide APIs for viewing this information.
