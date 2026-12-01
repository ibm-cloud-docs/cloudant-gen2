---

copyright:
  years: 2015, 2026
lastupdated: "2026-12-01"

keywords: cloudant query, query parameters, query troubleshooting, query performance, monitor query usage, query scalability

subcollection: cloudant-gen2

---

{{site.data.keyword.attribute-definition-list}}

# Monitoring for inefficient {{site.data.keyword.cloudant_short_notm}} Query requests
{: #monitor-for-inefficient-query-requests}

Detect inefficient {{site.data.keyword.cloudant_short_notm}} Query requests by monitoring execution_stats. Track the query inefficiency ratio, set alert thresholds, and fix slow ones.
{: shortdesc}

This topic describes how to monitor the
{{site.data.keyword.cloudant_short_notm}} Query requests that your application
makes. Finding and fixing inefficient queries is essential to application
stability and scaling.

Because {{site.data.keyword.cloudant_short_notm}} Query is flexible, you can
construct queries that scan a large amount of data, or even all the data in your
database, to generate the result set. Such queries are _inefficient_ and degrade
performance as data volume grows. Detecting and fixing these queries is critical.

## Detecting inefficient queries using `execution_stats`
{: #detect-inefficient-query}

[{{site.data.keyword.cloudant_short_notm}} query
requests](/docs/apis/cloudant/cloudant-gen2#postfind) can return information that helps you
detect inefficient queries. If you add `"execution_stats": true` to the
JSON query that you send to {{site.data.keyword.cloudant_short_notm}}, the response includes
statistics about the query execution.

These statistics are free to return and don't slow your query down. Request them in every query.
{: tip}

When you request `execution_stats`, the response from {{site.data.keyword.cloudant_short_notm}} includes the following structure:

```json
"execution_stats": {
  "execution_time_ms": 14.37,
  "results_returned": 163,
  "total_docs_examined": 172,
  "total_keys_examined": 172,
}
```
{: codeblock}

The following table describes the fields in the `execution_stats` JSON structure. Each field shows how efficiently the query was processed and how much data was involved.

| **Field Name**           | **Description**                                                                 |
|--------------------------|---------------------------------------------------------------------------------|
| `execution_time_ms`      | Time taken to execute the query, measured in milliseconds.         |
| `results_returned`       | Number of results returned by the query.                         |
| `total_docs_examined`    | Total number of documents scanned during execution, regardless of match.       |
| `total_keys_examined`    | Total number of index keys examined to fulfill the query.                       |
{: caption="Fields in the execution_stats structure" caption-side="bottom"}

### Deriving actionable metrics from `execution_stats`

Your application must read the `execution_stats` from the {{site.data.keyword.cloudant_short_notm}} response and send them as metrics to your chosen metrics provider.

Two key metrics can be derived from the `execution_stats` structure:

| **Metric**                         | **Formula / Source**                                      | **Purpose**                                                                 |
|-----------------------------------|------------------------------------------------------------|------------------------------------------------------------------------------|
| **Execution Time (ms)**           | `execution_time_ms`                                        | Measures latency of query execution. Useful for detecting latency spikes. |
| **Query Inefficiency Ratio**        | `total_docs_examined / results_returned`                   | Indicates how many documents are scanned per result returned. High values suggest problem queries. |
{: caption="Metrics derived from execution_stats" caption-side="bottom"}

The execution time metric shows queries only after they become problems. The _query inefficiency ratio_ helps you find and fix queries _before_ they cause outages for your applications.


### Monitoring query execution time

Use the _execution time (ms)_ metric to detect slow queries affecting user experience or throughput.

Set thresholds based on expected performance. For example:

- Warn if execution time exceeds **50 ms**.
- Send a critical alert if execution time exceeds **200 ms**.

These thresholds help you catch both temporary incidents and long-term trends in
query performance.

### Monitoring query efficiency

Use the _query inefficiency ratio_ to detect inefficient queries _before_ they
create problems. High inefficiency ratios indicate queries that are likely to
affect your application's service quality.

A histogram of inefficiency ratios helps you spot problematic queries. Attach a label
that contains the query name to each metric to narrow
down which queries need your attention.

Continue monitoring this ratio as your data set grows. A small data set might
have so few documents that the ratio looks safe. As the number of
documents increases, the ratio can become significantly worse.

Sudden changes in query efficiency might also indicate unexpected
changes in data patterns that are worth investigating.

Use the following recommended histogram buckets:

| **Efficiency Bucket** | **Interpretation**                               |
|-----------------------|--------------------------------------------------|
| 0–10                  | Efficient query                                  |
| 10–100                | Inefficient; plan to fix                         |
| 100+                  | Severe inefficiency; needs immediate attention   |
{: caption="Recommended histogram buckets for the query inefficiency ratio" caption-side="bottom"}

## Fixing inefficient queries

After you identify problematic queries, ideally before they
become a problem, you can improve their efficiency.

For a complete guide to creating efficient and scalable indexes and queries, see [{{site.data.keyword.cloudant_short_notm}} Query performance optimization](/docs/cloudant-gen2?topic=cloudant-gen2-cloudant-query-performance-guide).
