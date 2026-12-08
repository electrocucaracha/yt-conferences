---
layout: default
title: "Two-Stage OTel Aggregation: Taming Istio Cardinality at 10k-Pod Scale - Evelyn (Chungyu) Chen, Yahoo"
nav_order: 198
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Evelyn Chong Yi Chen, a principal production engineer at Yahoo, presents a case study on resolving severe metric cardinality issues in a large-scale Kubernetes cluster by leveraging 100% vanilla Op..."
resource: "https://www.youtube.com/watch?v=oSeh9rtD_ZM"
youtube_stats:
  view_count: 0
  channel_subscriber_count: 141000
tags:
  - kubecon-cloudnativecon-north-america-2026
  - video
  - learning
status: stable
generated:
  by: "process:yt-summarizer-okf"
  at: "2026-12-07T16:49:51+00:00"
---

# Summary

Evelyn Chong Yi Chen, a principal production engineer at Yahoo, presents a case study on resolving severe metric cardinality issues in a large-scale Kubernetes cluster by leveraging 100% vanilla OpenTelemetry.
By implementing a two-tier aggregation pipeline using native processors, the team reduced active metric series from over 2 million to 240,000, achieving an 86% reduction and saving approximately $140,000 annually in vendor costs.
The solution involves stripping high-cardinality identity labels like pod and container IDs, promoting application labels to the resource level for proper grouping, and performing mathematical aggregation directly within the cluster before data is shipped to external vendors.
A critical challenge encountered was the corruption of cumulative counters during aggregation, which was resolved by converting metrics to delta format to ensure data integrity and prevent misleading rate calculations.
The talk concludes with verification methods that confirmed the accuracy of the aggregated data against raw metrics, highlighting the importance of rigorous testing to avoid silent data loss and ensure reliable observability.

# Main Points

|   # | Main point                                                                                                                                                    |
| --: | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | Evelyn Chong Yi Chen, a principal production engineer at Yahoo, presented a solution to reduce metric cardinality in Kubernetes using vanilla OpenTelemetry.  |
|   2 | The production cluster consists of over 800 nodes, 24,000 pods, and handles 400,000 requests per second.                                                      |
|   3 | The initiative reduced active series from over 2 million to 240,000, achieving an 86% reduction and saving $140,000 annually on a single cluster.             |
|   4 | High cardinality was caused by service mesh metadata, such as 20 labels for a single integer, and auto-collector enrichment with pod names and container IDs. |
|   5 | Histogram metrics with default 20 buckets and multiple metric families contributed to 1.7 million active series during non-peak traffic.                      |
|   6 | The solution uses native OpenTelemetry processors within the cluster to clean data before shipping to vendors, avoiding custom hacks and vendor lock-in.      |
|   7 | A two-tier model is employed where agents collect data on nodes and pass it to a gateway layer for final aggregation before vendor transmission.              |
|   8 | The OpenTelemetry data model is layered, with resource attributes at the top level and data point attributes at the bottom level.                             |
|   9 | The transform processor is used to delete high-cardinality identity labels like pod name, pod ID, and container ID at the resource level.                     |
|  10 | The group by attribute processor promotes specific keys, such as app name, to the resource level to enable proper grouping.                                   |
|  11 | The batch processor is essential before grouping to ensure data points are merged correctly rather than passing through individually.                         |
|  12 | The metric transform processor performs the actual aggregation math, such as summing values, to reduce series count on the node.                              |
|  13 | Execution order is critical: transform strips identity, group by attribute promotes grouping keys, and metric transform performs the sum.                     |
|  14 | A critical issue arose where cumulative counters broke when pods restarted, causing counter values to drop and corrupting data.                               |
|  15 | The fix involved converting cumulative counters to delta using the cumulative to delta processor before aggregation to prevent baseline corruption.           |
|  16 | Downstream queries required adaptation, replacing rate functions with sum over time divided by the window to handle delta metrics correctly.                  |
|  17 | Verification involved running raw and aggregated data side by side to prove accuracy, with aggregated data showing a 74% reduction in one test case.          |
|  18 | Mathematical checks confirmed that aggregated data maintained the same story as raw data, with ratios landing between 89% and 97% for stable workloads.       |
|  19 | A data collision issue occurred when multiple gateway pods pushed metrics in the same second, causing only the last value to be stored by the backend.        |
|  20 | The team stripped identity labels like container ID and pod name because metrics are used for overall service health, not individual pod debugging.           |
|  21 | The final playbook emphasizes using OpenTelemetry processors to reduce cardinality, convert counters to delta, and update downstream queries accordingly.     |

# Video

[![Video thumbnail](https://img.youtube.com/vi/oSeh9rtD_ZM/hqdefault.jpg)](https://www.youtube.com/watch?v=oSeh9rtD_ZM)

[Watch on YouTube](https://www.youtube.com/watch?v=oSeh9rtD_ZM)
