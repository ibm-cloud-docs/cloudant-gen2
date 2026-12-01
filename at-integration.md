---

copyright:
  years: 2019, 2026
lastupdated: "2026-12-01"

keywords: principal, action, resource, timestamp, access audit logs, user-initiated activities

subcollection: cloudant-gen2

---

{{site.data.keyword.attribute-definition-list}}

# Routing {{site.data.keyword.cloudant_short_notm}} audit events with Activity Tracker
{: #auditing_events-for-cloudant}

Route {{site.data.keyword.cloudant_short_notm}} auditing events to destinations of your choice by using Activity Tracker. Configure targets and routes to meet your audit requirements.
{: shortdesc}

You can use {{site.data.keyword.atracker_full}}, a platform service, with {{site.data.keyword.cloudantfull}} to route auditing events in your account to destinations of your choice. You configure targets and routes that define where the activity tracking events are sent. {{site.data.keyword.atracker_full_notm}} records user-initiated activities that change the state of a service in {{site.data.keyword.cloud}}. You can use this platform service to investigate abnormal activity and critical actions, and to comply with regulatory audit requirements. You can also receive alerts about actions as they happen. The collected events comply with the {{site.data.keyword.cloud_notm}} Auditing Data Federation (CADF) standard. For more information, see [Auditing events](/docs/cloudant-gen2?topic=cloudant-gen2-at_events).
