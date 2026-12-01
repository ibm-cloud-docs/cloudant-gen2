---

copyright:
  years: 2026, 2026
lastupdated: "2026-12-01"

subcollection: cloudant-gen2

keywords: Cloudant CLI migration, Gen 1 to Gen 2, CLI commands, resource commands

content-type: reference
---

{{site.data.keyword.attribute-definition-list}}

# Migrating from Gen 1 to Gen 2 {{site.data.keyword.cloudant_short_notm}} CLI commands
{: #cli-migration-guide}

[Gen 2]{: tag-purple}

Migrate your scripts from Gen 1 to Gen 2 {{site.data.keyword.cloudant_short_notm}} CLI commands. Review prerequisites, RESOURCE_ID, a side-by-side comparison, and key differences.
{: shortdesc}

{{site.data.keyword.cloudant_short_notm}} Gen 2 uses {{site.data.keyword.cloud_notm}} resource management for configuration that {{site.data.keyword.cloudant_short_notm}}-specific functions handled in Gen 1. As a result, the `ibmcloud cloudant` CLI plug-in (alias `cl`) supports only Gen 1 instances. For Gen 2 instances, use the `ibmcloud resource` CLI commands described in this topic.

This topic provides a side-by-side comparison of Gen 1 and Gen 2 CLI commands to help you migrate your scripts and workflows.

## Prerequisites
{: #cli-migration-prereq}

* Install the [{{site.data.keyword.cloud_notm}} CLI](/docs/cli?topic=cli-getting-started).
* Install `jq` for JSON parsing. You can install it using your system's package manager (for example, `brew install jq` on macOS, `apt-get install jq` on Ubuntu).
* Log in to your {{site.data.keyword.cloud_notm}} account with the [`ibmcloud login` command](/docs/cli?topic=cli-ibmcloud_cli#ibmcloud_login).

## Understanding RESOURCE_ID
{: #cli-migration-resource-id}

In the commands on this page, `RESOURCE_ID` refers to the Cloud Resource Name (CRN) or GUID of your {{site.data.keyword.cloudant_short_notm}} service instance. You can find this by running `ibmcloud resource service-instances` or in the {{site.data.keyword.cloud_notm}} console.

To retrieve the GUID or CRN of your service instance by name:

```sh
# Get GUID of the service instance by service name
ibmcloud resource service-instance SERVICE_NAME --guid
# Get CRN of the service instance by service name
ibmcloud resource service-instance SERVICE_NAME --crn
```
{: pre}

## Command comparison
{: #cli-migration-commands}

The following sections show Gen 1 and Gen 2 command equivalents for common {{site.data.keyword.cloudant_short_notm}} operations.

### Retrieve service URL
{: #cli-migration-url}

Retrieve the service URL from the given {{site.data.keyword.cloudant_short_notm}} resource.

#### Gen 1
{: #cli-migration-url-gen1}

```sh
ibmcloud cloudant url --resource-id RESOURCE_ID
```
{: pre}

#### Gen 2
{: #cli-migration-url-gen2}

```sh
# Public URL
ibmcloud resource service-instance RESOURCE_ID -o json | jq '.[0].extensions.dataservices.connection.public_endpoint_url'
# VPE (private) URL
ibmcloud resource service-instance RESOURCE_ID -o json | jq '.[0].extensions.dataservices.connection.vpe_url'
```
{: pre}

### View capacity
{: #cli-migration-capacity}

View the provisioned throughput capacity of an {{site.data.keyword.cloudant_short_notm}} instance.

#### Gen 1
{: #cli-migration-capacity-gen1}

```sh
ibmcloud cloudant capacity
```
{: pre}

#### Gen 2
{: #cli-migration-capacity-gen2}

```sh
ibmcloud resource service-instance RESOURCE_ID -o json | jq '.[0].extensions.dataservices.cloudant.capacity_units'
```
{: pre}

### Update capacity
{: #cli-migration-capacity-update}

Update the provisioned throughput capacity of an {{site.data.keyword.cloudant_short_notm}} instance.

#### Gen 1
{: #cli-migration-capacity-update-gen1}

```sh
ibmcloud cloudant capacity-update --blocks BLOCKS
```
{: pre}

#### Gen 2
{: #cli-migration-capacity-update-gen2}

```sh
ibmcloud resource service-instance-update RESOURCE_ID -p '{"dataservices": {"cloudant": {"capacity_units" : BLOCKS}}}'
```
{: pre}

### View audit events
{: #cli-migration-audit-events}

View the event types that the {{site.data.keyword.cloudant_short_notm}} instance sends to {{site.data.keyword.atracker_full_notm}}. Management events are always enabled and cannot be disabled.

#### Gen 1
{: #cli-migration-audit-events-gen1}

```sh
ibmcloud cloudant events-config
```
{: pre}

#### Gen 2
{: #cli-migration-audit-events-gen2}

```sh
ibmcloud resource service-instance RESOURCE_ID -o json | jq '.[0].extensions.dataservices.cloudant.configuration.audit'
```
{: pre}

### Update audit events
{: #cli-migration-audit-events-update}

Update the event types that the {{site.data.keyword.cloudant_short_notm}} instance sends to {{site.data.keyword.atracker_full_notm}}. Management events are always enabled and cannot be disabled.

#### Gen 1
{: #cli-migration-audit-events-update-gen1}

```sh
ibmcloud cloudant events-config-update --types management,data
```
{: pre}

#### Gen 2
{: #cli-migration-audit-events-update-gen2}

```sh
ibmcloud resource service-instance-update RESOURCE_ID -p '{"dataservices": {"cloudant": {"configuration" : {"audit" : {"data_events": true}}}}}'
```
{: pre}

### View current throughput
{: #cli-migration-throughput}

View current provisioned throughput capacity consumption for the {{site.data.keyword.cloudant_short_notm}} instance, including reads, writes, and global queries per second.

#### Gen 1
{: #cli-migration-throughput-gen1}

```sh
ibmcloud cloudant throughput
```
{: pre}

#### Gen 2
{: #cli-migration-throughput-gen2}

Use the {{site.data.keyword.cloud_notm}} Monitoring API to [extract and view metrics](/docs/monitoring?topic=monitoring-metrics_api). For CLI usage, `curl` is a good option, though many alternatives are available.

This example obtains the rate over the range one minute before the most recent available data point.

Replace the example Bearer token with your own [IAM OAuth token](/docs/monitoring?topic=monitoring-mon-curl#mon-curl-query), and the `time` parameter with your own evaluation timestamp. `MONITORING_RESOURCE_ID` is the GUID of your {{site.data.keyword.mon_full_notm}} instance, not your {{site.data.keyword.cloudant_short_notm}} instance.
{: note}

```sh
curl "https://us-south.monitoring.cloud.ibm.com/api/v2/promql/query?query=rate(ibm_cloudant_permitted_operations_total%7Bibm_service_instance%3D%22RESOURCE_ID%22%7D%5B1m%5D)&time=2015-07-01T20:10:51.781Z" \
  -H 'Authorization: Bearer A1b2C3QiOiIyMDE4MDgxNDAwMDAwMDAwMDAwMDBjNzYwNzY2YjYxYjYwYjYwIiwidHlwIjoiSldUIiwiYWxnIjoiUlMyNTYifQ.eyJzdWIiOiJ1c2VyQGdtYWlsLmNvbSIsImF1ZCI6Imh0dHBzOi8vaWF1LmNsb3VkLmlibS5jb20iLCJpYXQiOjE2ODg4ODg4ODgsImV4cCI6MTY4ODg5MjQ4OCwiaXNzIjoiaHR0cHM6Ly9pYXUuY2xvdWQuaWJtLmNvbSIsInNjb3BlIjpbImNsb3VkLnJlYWRlciJdfQ.SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c' \
  -H 'IBMInstanceID: MONITORING_RESOURCE_ID'
```
{: pre}

## Key differences
{: #cli-migration-differences}

When you migrate from Gen 1 to Gen 2 CLI commands, keep these key differences in mind:

* **Command prefix**: Gen 1 uses `ibmcloud cloudant`, while Gen 2 uses `ibmcloud resource`.
* **Resource identification**: In Gen 1, you set the service URL configuration once and subsequent commands use that stored configuration. In Gen 2, you must pass `RESOURCE_ID` (CRN or GUID) explicitly with each command.
* **JSON parsing**: Gen 2 commands return JSON output that requires `jq` to extract specific values.
* **Output format**: Gen 2 commands return more detailed JSON structures than Gen 1.

## Next steps
{: #cli-migration-next-steps}

* Review the [{{site.data.keyword.cloudant_short_notm}} Gen 2 CLI reference](/docs/cloudant-gen2?topic=cloudant-gen2-cloudant-cli) for complete Gen 2 command documentation.
* Review the [{{site.data.keyword.cloudant_short_notm}} Gen 1 CLI reference](/docs/Cloudant?topic=Cloudant-cloudant-cli) for Gen 1 command documentation.
* Learn more about [{{site.data.keyword.cloud_notm}} resource management commands](/docs/cli?topic=cli-ibmcloud_cli).
* Explore the [{{site.data.keyword.cloud_notm}} Monitoring API](/docs/monitoring?topic=monitoring-metrics_api) for throughput metrics.
