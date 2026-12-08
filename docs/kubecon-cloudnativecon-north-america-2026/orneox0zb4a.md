---
layout: default
title: "Feeding the GPU: Streaming Data into Training,... Dheeraj Kapur & Deepak Choudhary, NVIDIA"
nav_order: 167
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: NVIDIA engineers Dheeraj Kapoor and Deepak presented a unified data pipeline architecture that streams data directly to GPUs and a lake house simultaneously using a single Arrow IPC stream.
resource: "https://www.youtube.com/watch?v=oRNeoX0zb4A"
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

NVIDIA engineers Dheeraj Kapoor and Deepak presented a unified data pipeline architecture that streams data directly to GPUs and a lake house simultaneously using a single Arrow IPC stream.
By converting row-based formats like OTLP or JSON into columnar Arrow IPC at the producer level, the system eliminates redundant conversion overhead, achieving approximately 40% faster ingestion compared to traditional methods.
The architecture utilizes a multi-tenant gateway to verify schemas and manage backpressure, followed by direct memory transfers to GPU memory via UCX for real-time inference and aggregation.
For durable storage, data is written to a WAL log and then encoded into Parquet for Delta Lake, achieving a throughput of 3 million points per second with zero data duplication during chaos testing.
Additionally, the team demonstrated that integrating Arrow IPC as a pluggable storage format in Iceberg significantly improves query performance, delivering up to 2x speedups in DuckDB and reducing input read costs by 70% in Trino.

# Main Points

|   # | Main point                                                                                                                                                                     |
| --: | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
|   1 | The presentation introduces a system that streams data directly into GPU memory and a lake house simultaneously using a single Arrow IPC stream.                               |
|   2 | Current bottlenecks in GPU pipelines often stem from slow data ingestion and conversion from row-based formats like OTLP or JSON to columnar formats on the CPU.               |
|   3 | Converting OTLP data to columnar format takes 3.5 times longer than using Arrow IPC for GPU paths and 1.3 times longer for lake house paths.                                   |
|   4 | Using Arrow IPC shifts the cost of object creation to the producer but results in a 40% faster overall pipeline when writing to multiple destinations like GPU and lake house. |
|   5 | Arrow IPC significantly reduces garbage collection overhead by generating under one object per point compared to 41 objects for JSON and 23 for Protobuf.                      |
|   6 | The proposed architecture uses a multi-tenant gateway that verifies schemas, enforces rate limits, and supports mTLS and OAuth authentication.                                 |
|   7 | Data is transferred from the gateway to GPU memory using DMA, with RDMA support planned for multi-GPU scenarios.                                                               |
|   8 | A durable log called WAL stores data to ensure durability and enable replay, with acknowledgments sent only after data is persisted to disk.                                   |
|   9 | The UCX manager coalesces small packets into larger 32 or 64 MB batches before pushing them to GPU memory to optimize processing.                                              |
|  10 | Schemas are kept on the CPU to avoid complex GPU processing, while data is managed in a FIFO buffer with a one-hour retention window.                                          |
|  11 | NV Comp library is used to decompress Arrow IPC frames directly on GPU, achieving scan speeds comparable to Parquet for 500 million rows.                                      |
|  12 | For the lake house path, data from the WAL is merged into large batches and encoded into Parquet format for storage in object stores like Delta Lake.                          |
|  13 | The system achieved a throughput of 3 million points per second with 20 pods, aiming to scale to 17 million points per second to handle trillions of daily events.             |
|  14 | Chaos testing demonstrated zero data duplicates over two weeks of repeated server crashes by using sequence numbers and SHA-256 digests for deduplication.                     |
|  15 | Arrow IPC was integrated as a pluggable storage format in Iceberg, resulting in 70% less input read for single-column scans in Trino.                                          |
|  16 | DuckDB achieved more than 2x speedup on cluster ID lookups by generating footers for Arrow IPC to compute aggregates without reading entire files.                             |
|  17 | Storage size for 1.5 billion rows with 20-30 columns is nearly identical between Arrow IPC and Parquet formats.                                                                |
|  18 | The system supports existing collectors like Alloy and Hotio, allowing users to enable Arrow conversion at the producer end without changing their data sources.               |
|  19 | Trino is the primary engine for ad-hoc compute due to high daily query volume, while DuckDB is being explored as a hot cache solution.                                         |
|  20 | The architecture allows for flexible deployment where data can be directed to either GPU or lake house, or both, depending on specific use cases.                              |

# Video

[![Video thumbnail](https://img.youtube.com/vi/oRNeoX0zb4A/hqdefault.jpg)](https://www.youtube.com/watch?v=oRNeoX0zb4A)

[Watch on YouTube](https://www.youtube.com/watch?v=oRNeoX0zb4A)
