---
layout: default
title: "From Kernel to Kubectl in 30 Seconds: eBPF Observability with Inspektor... Qasim Sarfraz, Microsoft"
nav_order: 285
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Kasim, a maintainer of Inspector Gadget, presents a tool designed to collect low-level kernel telemetry and enrich it with Kubernetes context to help users understand workload behavior."
resource: "https://www.youtube.com/watch?v=OuVJv7heInE"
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

Kasim, a maintainer of Inspector Gadget, presents a tool designed to collect low-level kernel telemetry and enrich it with Kubernetes context to help users understand workload behavior.
He demonstrates how the tool can trace DNS requests across a cluster, providing detailed information such as query responses, latency, and response codes to aid in troubleshooting.
The presentation explains the underlying architecture, where eBPF programs stored in an OCI registry are pulled by Inspector Gadget pods on each node to load BPF programs and add Kubernetes context before the data is consumed by the CLI.
Kasim categorizes the available gadgets into topers, snapshots, trace/profiling, and special purpose tools, noting that these can be accessed via kubectl, a desktop app, a Headlamp plugin, an MCP server, or a Go API.
He also provides a live demo of extending an official DNS gadget by adding an Extended DNS Errors (EDE) field, showing how users can customize and build their own gadget images through a CI pipeline.
Finally, he outlines future plans for GPU observability and multi-tenancy, and invites the audience to engage with the project at KubeCon events.

# Main Points

|   # | Main point                                                                                                                                                                                                                                |
| --: | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | Inspector Gadget collects low-level kernel telemetry and enriches it with Kubernetes information to visualize workload behavior.                                                                                                          |
|   2 | The trace DNS gadget allows users to troubleshoot DNS scenarios by tracing all DNS requests within a cluster.                                                                                                                             |
|   3 | The output of the trace DNS command includes workload context, query and response details, response codes, and latency metrics.                                                                                                           |
|   4 | Gadgets are eBPF programs stored in an OCI registry along with metadata.                                                                                                                                                                  |
|   5 | When a command is executed, the Inspector Gadget pod on each node pulls the image, loads the BPF programs, adds Kubernetes context, and prepares data for CLI consumption.                                                                |
|   6 | The tool enables a transition from kernel-level data to kubectl consumption within seconds.                                                                                                                                               |
|   7 | Officially maintained gadgets are categorized into topers for identifying problematic parts, snapshots for inspecting workload state, trace or profile gadgets for in-depth analysis, and special purpose gadgets for specific use cases. |
|   8 | The complete catalog of gadgets is available on the Artifact Hub, and source code is accessible via provided links.                                                                                                                       |
|   9 | Telemetry can be consumed through methods other than kubectl, including the IG desktop app, a Headlamp plugin, an MCP server, and a Go Lang API for embedding.                                                                            |
|  10 | Users can extend official gadgets by modifying the code to add specific context, such as the EDE field for extended DNS errors.                                                                                                           |
|  11 | After modifying a gadget and pressing the merge button, CI kicks in to push the new gadget image to the registry.                                                                                                                         |
|  12 | The modified gadget image can then be executed from the terminal to display the newly added fields in the response.                                                                                                                       |
|  13 | The project is working on adding GPU observability to allow profiling of GPU workloads.                                                                                                                                                   |
|  14 | Multi-tenancy features are being developed to allow developers to run gadgets in specific namespaces.                                                                                                                                     |
|  15 | The team is actively seeking new use cases for the project.                                                                                                                                                                               |
|  16 | KubeCon activities include a talk on GPU observability, a counter fest session on building custom gadgets, and a presence at the Project Pavilion.                                                                                        |

# Video

[![Video thumbnail](https://img.youtube.com/vi/OuVJv7heInE/hqdefault.jpg)](https://www.youtube.com/watch?v=OuVJv7heInE)

[Watch on YouTube](https://www.youtube.com/watch?v=OuVJv7heInE)
