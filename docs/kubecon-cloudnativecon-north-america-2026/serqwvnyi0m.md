---
layout: default
title: "AI Gateways in Practice: Model Routing, Inference Scheduling, and MCP... Yuke Ning, Alibaba Cloud"
nav_order: 88
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Yukun Ning from Alibaba Cloud presents a technical overview of Higress, a Kubernetes-based AI gateway built on Envoy and Istio, designed to manage three distinct types of AI workloads: hosted model..."
resource: "https://www.youtube.com/watch?v=SerQWvNyI0M"
youtube_stats:
  view_count: 0
  like_count: 1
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

Yukun Ning from Alibaba Cloud presents a technical overview of Higress, a Kubernetes-based AI gateway built on Envoy and Istio, designed to manage three distinct types of AI workloads: hosted model providers, self-hosted GPU models, and Model Context Protocol (MCP) tool integrations.
For hosted models, the gateway employs an AI proxy plugin to handle provider-specific protocol translation, API key injection, and model mapping, while implementing stateless provider fallback mechanisms that trigger on specific error codes like 429 or 503 to ensure availability without confusing this with per-key failover.
When routing to self-hosted models, the talk details the use of the Gateway API Inference Extension, which allows the gateway to delegate scheduling decisions to an Endpoint Picker (EPP) via external processing, enabling advanced load balancing based on real-time metrics such as KV cache utilization and queue depth, with options for either embedded or external EPP architectures depending on cluster scale and complexity.
The presentation also covers MCP support, where the gateway can transform existing REST APIs into MCP tools, proxy existing MCP servers for centralized security and auditing, and bridge different MCP transport versions to ensure compatibility between clients and servers.
Finally, Ning highlights the importance of conformance testing, noting that Higress passes core Gateway API and Inference Extension tests, and encourages feedback from teams managing mixed AI and inference traffic to refine these routing and failure-handling strategies.

# Main Points

|   # | Main point                                                                                                                                                                                 |
| --: | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
|   1 | The talk covers an AI gateway on Kubernetes handling hosted model calls, self-hosted GPU inference, and MCP tool requests using Higress built on Envoy and Istio.                          |
|   2 | Hosted model routing uses model router plugins to extract model fields from JSON bodies into headers for route matching and provider selection.                                            |
|   3 | The AI proxy plugin handles provider-specific protocol translation, API key injection, and model name rewriting across 38 supported provider types.                                        |
|   4 | Provider fallback is configured on AI routes to switch to backup providers and models when primary providers return 503 or 429 status codes.                                               |
|   5 | Fallback mechanisms use Envoy internal redirects to replace request bodies and route to backup providers while maintaining client visibility through response headers.                     |
|   6 | API key failover within a provider is distinct from provider fallback, with key rotation managed by health checks and cooldowns in the AI proxy.                                           |
|   7 | Self-hosted model scheduling requires considering GPU replica states like KV cache utilization, queue depth, and prefix cache locality rather than simple round-robin.                     |
|   8 | The Gateway API inference extension introduces inference pools that point to model server pods and reference an external endpoint picker for scheduling decisions.                         |
|   9 | The gateway uses external processing to send request attributes to the endpoint picker, which returns the selected pod address for load balancing.                                         |
|  10 | Embedded pickers inside the gateway use per-host metrics and Redis for shared state, while external pickers provide richer model-serving signals and pluggable scheduling pipelines.       |
|  11 | Failure handling differs between embedded and external pickers, with embedded pickers falling back to standard load balancing and external pickers offering fail-open or fail-close modes. |
|  12 | Conformance testing ensures gateway implementations adhere to Gateway API and inference extension standards, with Higress passing core test suites for both profiles.                      |
|  13 | MCP integration allows gateways to convert REST APIs into MCP tools, proxy existing MCP servers, and bridge clients and servers using different transport protocols.                       |
|  14 | The MCP server plugin defines tools with input schemas and request templates, enabling agents to call REST endpoints without exposing API keys directly.                                   |
|  15 | MCP HTTP transport has evolved from HTTP plus SSE in 2024 to streamable HTTP in 2025 and self-contained requests in 2026, requiring gateway support for version bridging.                  |
|  16 | Design choices include separating API key failover from provider fallback, using inference pools for self-hosted models, and explicitly handling MCP version differences.                  |
|  17 | All discussed plugins and samples are available in the Higress repository, with conformance reports providing reproducible evidence of standard compliance.                                |

# Video

[![Video thumbnail](https://img.youtube.com/vi/SerQWvNyI0M/hqdefault.jpg)](https://www.youtube.com/watch?v=SerQWvNyI0M)

[Watch on YouTube](https://www.youtube.com/watch?v=SerQWvNyI0M)
