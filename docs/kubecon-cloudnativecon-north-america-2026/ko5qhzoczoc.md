---
layout: default
title: "Running Stateful Analytics on Kubernetes:... Seth McCombs, Independent & Karim Alibhai, AcuityMD"
nav_order: 66
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "At KubeCon, Seth McCombs and Kareem presented a comparative analysis of running stateful DuckDB analytics on Kubernetes, contrasting the infrastructure-focused approach of Graybeam with the applica..."
resource: "https://www.youtube.com/watch?v=Ko5QHzOczoc"
youtube_stats:
  view_count: 0
  like_count: 3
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

At KubeCon, Seth McCombs and Kareem presented a comparative analysis of running stateful DuckDB analytics on Kubernetes, contrasting the infrastructure-focused approach of Graybeam with the application-centric strategy of Acuity MD.
Graybeam, which serves as a cost-optimized proxy between Snowflake and BI tools, prioritized handling large volumes of customer data by implementing custom query dispatching, spot-instance tolerance, and NVMe caching to manage costs and performance.
In contrast, Acuity MD, a sales targeting platform requiring sub-second query latency, initially struggled with data freshness and cache integrity issues caused by downloading data at query time.
To resolve this, Acuity MD adopted a "data as packages" model, utilizing dimensional reduction and dictionary encoding to shrink data size from terabytes to gigabytes, and treating data releases like software deployments with versioning, pull request reviews, and canary releases.
This shift allowed Acuity MD to achieve deterministic data integrity, faster rollbacks, and improved observability, demonstrating that while DuckDB’s embedded nature offers flexibility, successful Kubernetes deployment requires tailoring infrastructure and data management strategies to specific business outcomes regarding cost, latency, and data volume.

# Main Points

|   # | Main point                                                                                                                                                          |
| --: | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | DuckDB is an embedded, in-process analytics database designed for SQL queries without a separate server, often described as "bring your own control plane."         |
|   2 | The talk compares infrastructure and application perspectives on running DuckDB on Kubernetes, specifically at Graybeam and Acuity MD.                              |
|   3 | Key design decisions for DuckDB platforms include data volume, freshness, query patterns, cost optimization, and data delivery methods.                             |
|   4 | Graybeam operates as a cost-optimized SaaS platform that routes queries between Snowflake and DuckDB to save customer costs.                                        |
|   5 | Graybeam uses a custom dispatcher to route queries based on worker memory usage and query size, with a circuit breaker to fail over to Snowflake.                   |
|   6 | Running DuckDB on Kubernetes presents challenges with ephemeral pods versus persistent NVMe data, requiring custom spot-instance tolerance logic.                   |
|   7 | Memory management is critical because DuckDB runs in-memory, and OOM kills can cause query loss, necessitating careful resource allocation.                         |
|   8 | Acuity MD provides a real-time sales targeting platform requiring sub-second query performance, unlike traditional BI reporting delays.                             |
|   9 | Acuity MD initially struggled with downloading data at query time, leading to high latency and poor cache locality due to round-robin dispatching.                  |
|  10 | To improve performance, Acuity MD adopted dimensional reduction and dictionary encoding to shrink data size from 5 terabytes to 100 gigabytes.                      |
|  11 | Acuity MD treats data products as versioned packages, using SSDs as immutable, read-only storage units that can be mounted across multiple nodes.                   |
|  12 | This package-based approach enables GitOps workflows, allowing data releases to be reviewed via pull requests, rolled back, and canary tested.                      |
|  13 | Versioned data packages provide better observability, integrity, and traceability compared to traditional mutable data warehouse updates.                           |
|  14 | The shift to pre-computed, versioned data packages eliminated the need for real-time pre-warming and reduced on-call incidents related to data consistency.         |
|  15 | Both companies found that DuckDB's flexibility allows for tailored infrastructure designs, but requires significant custom engineering for dispatching and caching. |

# Video

[![Video thumbnail](https://img.youtube.com/vi/Ko5QHzOczoc/hqdefault.jpg)](https://www.youtube.com/watch?v=Ko5QHzOczoc)

[Watch on YouTube](https://www.youtube.com/watch?v=Ko5QHzOczoc)
