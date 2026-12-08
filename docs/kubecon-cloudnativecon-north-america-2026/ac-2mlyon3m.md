---
layout: default
title: "Cortex: Surviving High Cardinality Metrics - Friedrich Gonzalez, Apple"
nav_order: 253
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "This presentation, delivered by a Cortex maintainer at KubeCon, addresses the challenges of high-cardinality metrics in observability systems and outlines strategies for detection, reduction, prote..."
resource: "https://www.youtube.com/watch?v=AC-2MlYOn3M"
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

This presentation, delivered by a Cortex maintainer at KubeCon, addresses the challenges of high-cardinality metrics in observability systems and outlines strategies for detection, reduction, protection, and performance optimization.
The speaker explains that unbounded labels such as user IDs or trace IDs create excessive series, leading to memory issues in ingesters and slow queries, and recommends moving such data to logs, traces, or exemplars instead.
To manage existing high-cardinality data, the talk details Cortex’s capabilities for setting per-tenant limits, monitoring active series with new trackers in version 1.22, and using Prometheus Remote Write V2 to reduce bandwidth and enable native histograms with custom buckets.
Additionally, the presentation highlights the introduction of Parquet format support for faster querying of large datasets, including sharding and caching improvements, as well as query-side protections like eviction thresholds to prevent overload.
Finally, the speaker notes that Cortex has completed a security audit as part of its CNCF graduation process, with all identified medium and low-severity issues fixed, and encourages users to upgrade to the latest release to benefit from these enhancements and security patches.

# Main Points

|   # | Main point                                                                                                                                                                             |
| --: | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | High cardinality metrics occur when unbounded labels like user IDs or trace IDs multiply the number of time series, creating sustainability issues for monitoring systems.             |
|   2 | Unbounded data such as session IDs, request IDs, and error messages should be stored in logs, traces, or exemplars rather than in metric labels.                                       |
|   3 | Cortex addresses high cardinality challenges through detection, reduction, protection, and speed optimization strategies.                                                              |
|   4 | Detection features include configurable limits for label names, series per tenant, and series per metric, with the Cortex_discard_samples_total metric exposing rate-limiting reasons. |
|   5 | New active series trackers in Cortex 1.22 allow monitoring specific unbounded labels to track active series counts per ingester.                                                       |
|   6 | A per-tenant cardinality API is in development to analyze historical high-cardinality data from specific dates and times.                                                              |
|   7 | Reducing network traffic is achieved by adopting Prometheus Remote Write V2, which uses an index table to reduce payload size compared to V1.                                          |
|   8 | Remote Write V2 enables native histograms with custom buckets, which reduce cardinality by consolidating multiple bucket series into a single active series.                           |
|   9 | Cortex supports reducing the resolution of native histograms to fit within byte limits, discarding samples if they cannot be reduced to the minimum schema.                            |
|  10 | Migration to native histograms can be facilitated by enabling the always_scrape_classic_histograms stanza to maintain compatibility while updating dashboards.                         |
|  11 | Data collectors can reduce cardinality at the source by dropping unbounded labels or aggregating data before sending it to Cortex.                                                     |
|  12 | Cortex 1.22 introduces query protection features that reject new work or evict long-running queries when CPU or heap thresholds are exceeded.                                          |
|  13 | The Parquet format is used to improve query performance by converting TSDB blocks into sharded files that allow retrieving exact chunks from object storage.                           |
|  14 | Parquet implementation includes sharding to handle column limits and a row range cache to optimize data retrieval in store gateways.                                                   |
|  15 | An independent security audit conducted for CNCF graduation identified medium and low-severity issues, all of which have been fixed in recent versions.                                |
|  16 | Users are advised to upgrade Cortex to apply security fixes, including protections against denial-of-service attacks caused by payload expansion in memory.                            |
|  17 | Best practices include setting up limits, monitoring discards, using native histograms, and leveraging Parquet for tenants with millions of active series.                             |
|  18 | Performance benchmarks for Parquet queries show significant improvements, with internal tests indicating at least a 65 percent performance gain.                                       |
|  19 | Aggregation in collectors is currently safe for single-collector deployments but requires complex pipelines for larger scale environments.                                             |

# Video

[![Video thumbnail](https://img.youtube.com/vi/AC-2MlYOn3M/hqdefault.jpg)](https://www.youtube.com/watch?v=AC-2MlYOn3M)

[Watch on YouTube](https://www.youtube.com/watch?v=AC-2MlYOn3M)
