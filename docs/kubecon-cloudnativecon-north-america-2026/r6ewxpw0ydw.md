---
layout: default
title: "From Bytes to Traces: A Deep Dive into... Rafael Roquetto, Isovalent @ Cisco & Mike Dame, Odigos"
nav_order: 229
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Mike Dame and Rafael Victo present the architecture of OpenTelemetry eBPF Instrumentation (OBI), a tool designed to provide observability without code changes or application restarts."
resource: "https://www.youtube.com/watch?v=r6EWXpW0ydw"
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

Mike Dame and Rafael Victo present the architecture of OpenTelemetry eBPF Instrumentation (OBI), a tool designed to provide observability without code changes or application restarts.
The system operates by translating user-defined intent into specific Process IDs (PIDs), utilizing a user-space pipeline that discovers processes, enriches them with metadata from sources like Kubernetes and Docker, and matches them against configured criteria.
Once a process is selected, OBI attaches eBPF programs to capture low-level data, such as TCP bytes, which are then analyzed to identify protocols like HTTP.
This data is structured into eBPF maps and sent to user space via ring buffers, where it is converted into core span structures and further enriched with service topology and metadata.
Finally, these enriched spans are processed to generate OpenTelemetry Protocol (OTLP) traces, metrics, and service graphs, while the presenters also discuss future integration plans with existing SDKs to avoid duplicate instrumentation.

# Main Points

|   # | Main point                                                                                                                  |
| --: | --------------------------------------------------------------------------------------------------------------------------- |
|   1 | OBI is an OpenTelemetry eBPF agent that provides observability without code changes or restarts.                            |
|   2 | The core mechanism relies on resolving user intent to specific Process IDs (PIDs) for instrumentation.                      |
|   3 | The user-space pipeline involves discovering processes, enriching metadata, matching criteria, and attaching eBPF programs. |
|   4 | A process watcher monitors new processes and uses a syscall probe on sys_bind to detect port changes efficiently.           |
|   5 | Enrichers add Kubernetes, Docker, and container metadata to the internal process adders struct for matching.                |
|   6 | The criteria matcher determines if a process matches configured static or dynamic selectors for instrumentation.            |
|   7 | The exact typer inspects the executable ELF file to determine which specific eBPF probes to attach.                         |
|   8 | Host-wide kprobes are loaded once, and specific PIDs are added to eBPF maps to filter relevant traffic.                     |
|   9 | Tracers include kernel hooks, TLS hooks, and Go probes derived from the Go auto-instrumentation project.                    |
|  10 | At the eBPF level, bytes are read into small buffers containing connection info and PID for initial processing.             |
|  11 | A dispatcher uses eBPF tail calls to route data to protocol-specific handlers like HTTP or gRPC.                            |
|  12 | The HTTP info struct tracks request context, timing, and status codes in an ongoing HTTP map.                               |
|  13 | Trace context propagation uses existing trace IDs if available or generates new ones for correlation.                       |
|  14 | Completed spans are sent to user space via an eBPF ring buffer for further processing.                                      |
|  15 | In user space, the request span struct serves as the core data structure for all protocols.                                 |
|  16 | Metadata is re-fetched using the PID to enrich spans with service names, namespaces, and hostnames.                         |
|  17 | Decorators handle name resolution, route calculation, and cardinality management for the span data.                         |
|  18 | The final request span structure is used to generate OTLP traces, Prometheus metrics, and service graphs.                   |
|  19 | Filtering can occur at the process matching stage or downstream after span enrichment.                                      |
|  20 | OBI aims to integrate with existing SDKs and agents like Java auto-instrumentation to avoid duplicate data.                 |
|  21 | The project supports dynamic selector APIs for adaptive instrumentation through code.                                       |

# Video

[![Video thumbnail](https://img.youtube.com/vi/r6EWXpW0ydw/hqdefault.jpg)](https://www.youtube.com/watch?v=r6EWXpW0ydw)

[Watch on YouTube](https://www.youtube.com/watch?v=r6EWXpW0ydw)
