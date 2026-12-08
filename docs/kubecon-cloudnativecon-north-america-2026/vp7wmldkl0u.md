---
layout: default
title: "Engineering High-Performance Telemetry Pipelines: Lessons from... Eduardo Silva, Palo Alto Networks"
nav_order: 148
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Eduardo Silva, the creator of Fluent Bit, presented the key engineering improvements in version 5.2, focusing on high-performance telemetry pipeline optimization."
resource: "https://www.youtube.com/watch?v=vp7WMLDKl0U"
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

Eduardo Silva, the creator of Fluent Bit, presented the key engineering improvements in version 5.2, focusing on high-performance telemetry pipeline optimization.
A major highlight is the introduction of Fluent TypeScript (FTS), a new Lua-based processor that provides a safer, typed interface for handling logs, metrics, and traces, resulting in approximately 40% lower CPU usage compared to the previous Lua interface.
The release also features significant architectural changes, including a "fast and slow path" for data processing that reduces redundant encoding/decoding steps, the implementation of memory arenas to minimize fragmentation, and multi-threaded concurrency to better utilize modern hardware.
Additionally, Silva introduced Fluent Bit Studio, an experimental web interface powered by WebAssembly that allows users to test pipeline configurations directly in their browsers, thereby reducing the risk of production failures.
The presentation emphasized the importance of continuous performance monitoring using tools like Perf and integrating AI into the development workflow to identify bottlenecks and optimize resource consumption, ultimately achieving higher throughput and lower memory usage compared to previous versions and competitors.

# Main Points

|   # | Main point                                                                                                                                                                                                               |
| --: | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
|   1 | Fluent Bit 5.2 is a major release focused on engineering high-performance telemetry pipelines and lessons learned from nearly a decade of development.                                                                   |
|   2 | A telemetry pipeline consists of inputs for data collection, processors for enrichment and filtering, routing for destination selection, and outputs for backend connectivity.                                           |
|   3 | The architecture supports pluggable components, concurrency management, and buffering strategies to ensure reliability and handle resource-constrained environments like edge devices and Kubernetes nodes.              |
|   4 | Fluent Bit 5.2 introduces a new processor called Fluent TypeScript (FTS), a Lua-based interface that provides typed primitives for safely processing logs, metrics, and traces.                                          |
|   5 | FTS offers a more user-friendly API compared to the legacy Lua interface, reducing the risk of errors while maintaining compatibility with OpenTelemetry formats.                                                        |
|   6 | Performance benchmarks indicate that FTS reduces CPU usage by approximately 40% compared to the previous Lua interface when processing Kubernetes metadata and other telemetry records.                                  |
|   7 | Fluent Bit Studio is a new experimental web interface that runs Fluent Bit natively in the browser using WebAssembly, allowing users to test configurations without deploying to production.                             |
|   8 | The browser-based version addresses common complaints about testing risks by enabling local validation of pipelines, though input and output plugins require emulation due to browser restrictions on network listeners. |
|   9 | Performance optimization in Fluent Bit 5.2 involves using the Linux tool Perf to identify expensive functions and leveraging AI agents to automate benchmarking and generate performance reports.                        |
|  10 | The internal data processing architecture has been optimized by implementing fast and slow paths, allowing direct conversion from OTLP to CFL records to avoid redundant MessagePack encoding and decoding steps.        |
|  11 | Memory management improvements include the use of arenas to predefine memory buffers, reducing allocation overhead and fragmentation, which results in a 27% to 31% reduction in reserved memory.                        |
|  12 | Data structure sizes have been optimized, such as reducing storage from 48 bytes to 8 bytes for certain fields, leading to significant cost savings when processing large volumes of data in cloud environments.         |
|  13 | Batch processing techniques are applied to data modifications to minimize repeated encoding and decoding operations, reducing CPU usage by 15% to 19% and increasing throughput.                                         |
|  14 | Concurrency has been improved by moving from a single-threaded model to a multi-threaded architecture where multiple threads can receive and process data, better utilizing multi-core systems.                          |
|  15 | File system buffering optimizations include using memory-mapped files and pre-allocating buffers to reduce disk I/O load, achieving an 18% to 22% reduction in load during high-ingestion scenarios.                     |
|  16 | Fluent Bit 5.2 achieves 1.5 times the throughput of version 5.1 and outperforms the Hotel Collector in OTLP processing while using less CPU.                                                                             |
|  17 | The development process emphasizes integrating AI tools for code analysis, testing, and workflow automation to continuously improve performance and safety.                                                              |
|  18 | Users are encouraged to monitor system workloads, integrate performance tools like Perf, and leverage AI frameworks to identify optimization opportunities in their own pipelines.                                       |

# Video

[![Video thumbnail](https://img.youtube.com/vi/vp7WMLDKl0U/hqdefault.jpg)](https://www.youtube.com/watch?v=vp7WMLDKl0U)

[Watch on YouTube](https://www.youtube.com/watch?v=vp7WMLDKl0U)
