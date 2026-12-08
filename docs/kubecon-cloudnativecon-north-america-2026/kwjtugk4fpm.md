---
layout: default
title: "New Traffic, New Rules: Standardizing AI-Aware... Nir Rozenbaum, NVIDIA & Keith Mattix, Solo.io"
nav_order: 249
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "The AI Gateway Working Group is standardizing AI-aware networking in Kubernetes to address the limitations of traditional resources for modern inference and agentic workloads."
resource: "https://www.youtube.com/watch?v=kwJTUGK4FPM"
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

The AI Gateway Working Group is standardizing AI-aware networking in Kubernetes to address the limitations of traditional resources for modern inference and agentic workloads.
A key proposal introduces "pre-routing filters" and payload processing, enabling gateways to inspect request bodies—such as extracting model names—to make dynamic routing decisions before a route is selected, thereby supporting body-based routing without external components.
To resolve the overuse of the Kubernetes Service resource, the group has proposed a new "Backend" resource that decouples backend connection details, such as TLS and external hostnames, from service discovery, alongside an "Endpoint Selector" that allows custom load balancing logic without the security risks and overhead of cluster IPs.
Additionally, the "Multi-Stage Route" concept standardizes the orchestration of complex inference pipelines, such as tokenization, prefill, and decode stages, by allowing routes to reference and sequence other routes while using payload processing to manage data flow between them.
These initiatives aim to consolidate fragmented AI networking efforts into a unified, extensible architecture within the Gateway API, with future work focusing on token-based rate limiting and broader community consolidation.

# Main Points

|   # | Main point                                                                                                                                                 |
| --: | ---------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | The AI Gateway Working Group aims to standardize AI-aware traffic management and APIs at the gateway layer in Kubernetes.                                  |
|   2 | Speakers include Nir from NVIDIA and Keith Maddox from Solo.io, who maintain Istio and Agent Substrate.                                                    |
|   3 | The group seeks to develop standardized APIs, leverage existing Gateway API standards, and create an extensible, plug-and-play architecture.               |
|   4 | Payload processing is proposed to enable routing based on request body content, such as model names, which traditional header-based routing cannot handle. |
|   5 | A new concept of pre-routing filters is introduced to allow ordered, guaranteed sequence of request modifications before route selection.                  |
|   6 | Dynamic filters are being developed to promote body fields, like model names, to headers to facilitate body-based routing.                                 |
|   7 | Current focus is on in-process payload processing, with external processing support planned as future work.                                                |
|   8 | The Kubernetes Service resource is described as overemployed, handling both frontend discovery and backend endpoint management.                            |
|   9 | The Backend resource proposal separates the backend role of Service into a dedicated resource for managing connection details, TLS, and protocols.         |
|  10 | Backend is not a full replacement for Service but serves specialized use cases like session persistence and external destination routing.                  |
|  11 | External Name Services are considered a security risk, making the Backend resource a safer alternative for routing to external AI endpoints.               |
|  12 | The Endpoint Selector proposal allows implementations to access groups of pods via label selectors without creating a Kubernetes Service.                  |
|  13 | This approach prevents bypassing custom inference routing logic that occurs when traffic uses standard Service cluster IPs or DNS names.                   |
|  14 | Routability is a new proposal to standardize how gateways specify address accessibility, such as cluster-internal or external reachability.                |
|  15 | This addresses the lack of a standard way to define gateway address types, which is critical for securing egress gateways and preventing open relays.      |
|  16 | Multi-stage routing is proposed to orchestrate complex inference workflows involving multiple steps like tokenization, prefill, and decode.                |
|  17 | This concept allows referencing existing routes to define sequence and conditions, reducing fragmentation in distributed inference projects.               |
|  18 | Payload processing is integrated with multi-stage routing to handle data transformation between stages, such as passing metadata from prefill to decode.   |
|  19 | Future goals include bringing current proposals to GA, implementing token-based rate limiting, and consolidating AI networking efforts within SIG Network. |
|  20 | The community is invited to join the GitHub repository, Slack, and community calls to contribute to standardizing AI-aware networking.                     |

# Video

[![Video thumbnail](https://img.youtube.com/vi/kwJTUGK4FPM/hqdefault.jpg)](https://www.youtube.com/watch?v=kwJTUGK4FPM)

[Watch on YouTube](https://www.youtube.com/watch?v=kwJTUGK4FPM)
