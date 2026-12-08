---
layout: default
title: "Fluent Bit: The Evolution of High-Performance Telemetry... Eduardo Silva, Palo Alto Networks"
nav_order: 286
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Fluent Bit 5.2 has been released, introducing significant enhancements to the open-source observability tool that collects, processes, and routes telemetry data such as logs, metrics, and traces."
resource: "https://www.youtube.com/watch?v=3mCWLQLb1N4"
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

Fluent Bit 5.2 has been released, introducing significant enhancements to the open-source observability tool that collects, processes, and routes telemetry data such as logs, metrics, and traces.
Key updates include a new journald collector for OpenTelemetry logs, improved throttling capabilities for slow destinations, and heavily optimized file system buffering for better performance and capacity.
A major addition is the new Fluent Typed Script (FTS) interface, which provides a fully typed Lua runtime for modifying logs, metrics, and traces, offering a safer and more efficient alternative to traditional scripting.
The release also emphasizes high performance with lower resource consumption compared to competitors like the OpenTelemetry Collector, and introduces the ability to run Fluent Bit natively in a browser via FluentBit Studio for pre-production testing.

# Main Points

|   # | Main point                                                                                                                                                               |
| --: | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
|   1 | Fluent Bit is a critical component in the observability space that acts as an agent or aggregator to move telemetry data such as logs, metrics, and traces for analysis. |
|   2 | The tool supports over one hundred connectors to collect data from multiple sources including journald, HTTP, and OTLP.                                                  |
|   3 | Fluent Bit allows users to filter out unwanted data and route information to multiple destinations within a telemetry pipeline.                                          |
|   4 | The architecture is built on plugins, making the pipeline extendable so users can create custom components for specific needs.                                           |
|   5 | A core vision of the project is to drive high performance while allowing users to connect with competitors and maximize efficiency.                                      |
|   6 | Version 5.2 introduces a new journald collector designed to convert data into OpenTelemetry logs.                                                                        |
|   7 | A new throttling feature allows users to slow down ingestion to destinations that are processing data slowly.                                                            |
|   8 | File system buffering has been heavily improved in terms of both performance and capacity.                                                                               |
|   9 | A new Fluent Typed Script interface provides a fully typed runtime for loading Lua scripts, reducing the risk of errors compared to previous untyped methods.            |
|  10 | The new interface includes a full API in Lua specifically for logs, allowing for easier data modification.                                                               |
|  11 | Users can aggregate metrics, manipulate labels, and apply selectors using the new Lua capabilities.                                                                      |
|  12 | Trace data can be filtered, enriched, or modified by applying logic to spans and attributes via Lua.                                                                     |
|  13 | Performance goals focus on increasing speed while consuming less CPU and memory resources compared to market alternatives.                                               |
|  14 | Benchmarks show Fluent Bit 5.2 outperforming version 5.1 and the OpenTelemetry Collector in throughput and CPU consumption when ingesting JSON and OTLP data.            |
|  15 | The new version reduces the time required to store data into the file system.                                                                                            |
|  16 | The new FTS interface is faster and uses less CPU than previous Lua implementations.                                                                                     |
|  17 | Fluent Bit can now be compiled to run natively in a web browser.                                                                                                         |
|  18 | This browser capability allows users to test Lua, FTS, and processor configurations before shipping them to production environments.                                     |
|  19 | The first implementation of this browser-based tool is called FluentBit Studio, which is available for immediate use.                                                    |
|  20 | An additional presentation is scheduled for Wednesday where a new Fluent Bit t-shirt exclusive to CubeCon will be given away.                                            |

# Video

[![Video thumbnail](https://img.youtube.com/vi/3mCWLQLb1N4/hqdefault.jpg)](https://www.youtube.com/watch?v=3mCWLQLb1N4)

[Watch on YouTube](https://www.youtube.com/watch?v=3mCWLQLb1N4)
