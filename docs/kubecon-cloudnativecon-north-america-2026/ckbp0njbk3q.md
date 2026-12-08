---
layout: default
title: "Evolution of Agentic Networking Stack in Envoy - Boteng Yao, Google & Yan Avlasov, Google, Inc."
nav_order: 209
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Senior Envoy maintainers from Google presented a retrospective on the project’s ten-year evolution, highlighting its role as a secure, high-performance data plane handling hundreds of millions of q..."
resource: "https://www.youtube.com/watch?v=CKbP0NJBK3Q"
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

Senior Envoy maintainers from Google presented a retrospective on the project’s ten-year evolution, highlighting its role as a secure, high-performance data plane handling hundreds of millions of queries per second across Google Cloud and other enterprises.
The discussion emphasized Envoy’s enhanced extensibility, particularly through new AI-specific business logic, dynamic modules, and stable APIs for Lua and WebAssembly, which allow for the implementation of complex agent and inference workloads.
A key focus was the introduction of the native AI gateway capabilities, including an AI protocol manager that facilitates model extraction, schema validation, smart routing, and API transcoding between various providers like Vertex AI and Gemini.
The presenters detailed support for the Model Context Protocol (MCP), enabling Envoy to act as a bridge for REST APIs to MCP servers, alongside a new Python SDK that simplifies the configuration of model policies and routing for developers.
Looking ahead, the roadmap outlines plans for semantic routing, flexible policy engines for agentic governance, advanced inference routing for cost efficiency, and significant architectural improvements to harden the platform against frontier model security scans.

# Main Points

|   # | Main point                                                                                                                                                  |
| --: | ----------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | Envoy has served as a stable data plane for a decade, handling hundreds of millions of QPS across Google Cloud and other enterprises.                       |
|   2 | Recent integrations include continuous security scanning by frontier models to enhance proxy stability and reliability.                                     |
|   3 | Extensibility is a core strength, supporting new AI-specific business logic, dynamic modules, Lua, Wasm, and X-DS mechanisms.                               |
|   4 | Envoy functions as a native AI gateway, providing LLM traffic understanding, JSON parsing, and API translation between providers like Vertex AI and Gemini. |
|   5 | The AI gateway includes a control layer for applying policies, smart model routing, and token usage tracking for observability and cost management.         |
|   6 | Envoy actively follows and influences evolving agentic protocols, including support for the latest MCP specifications.                                      |
|   7 | A new AI protocol manager introduces AI filter chains to handle model extraction, schema validation, routing, and transcoding.                              |
|   8 | The AI protocol manager integrates with existing Envoy filters for rate limiting, external processing, and access logging.                                  |
|   9 | Memory management features include an external buffer interface to cache large request bodies for advanced processing.                                      |
|  10 | Native AI filters support request info, transcoding, model routing, and guardrails within the existing HTTP filter framework.                               |
|  11 | Envoy supports Model Context Protocol (MCP) for distributed services, tool-based routing, and spec validation.                                              |
|  12 | Users can convert REST APIs to MCP servers using Envoy's native REST bridge without additional proxy layers.                                                |
|  13 | A new Python SDK allows developers to define model policies and routing configurations easily, integrating with Google ADK.                                 |
|  14 | The ecosystem supports three layers: data plane for developers, gateway for Kubernetes, and core infrastructure.                                            |
|  15 | The upcoming roadmap includes semantic routing to smartly direct inference requests based on flexible policy engines.                                       |
|  16 | Future development aims to support the long tail of model providers and advanced inference routing for disaggregated serving.                               |
|  17 | Architectural improvements are underway to harden Envoy against frontier model security scans in the coming year.                                           |

# Video

[![Video thumbnail](https://img.youtube.com/vi/CKbP0NJBK3Q/hqdefault.jpg)](https://www.youtube.com/watch?v=CKbP0NJBK3Q)

[Watch on YouTube](https://www.youtube.com/watch?v=CKbP0NJBK3Q)
