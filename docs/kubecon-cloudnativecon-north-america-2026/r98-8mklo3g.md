---
layout: default
title: "Gateway API Project Upda... Evaline Ju, Norwin Schnyder, Ricardo Katz, Lior Lieberman & Grant Spence"
nav_order: 140
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Gateway API, a Kubernetes project designed to replace the frozen Ingress API, has reached version 1.7 with over 30 implementations and a focus on standardizing Layer 7 and Layer 4 traffic management."
resource: "https://www.youtube.com/watch?v=r98-8mKLO3g"
youtube_stats:
  view_count: 161
  like_count: 2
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

Gateway API, a Kubernetes project designed to replace the frozen Ingress API, has reached version 1.7 with over 30 implementations and a focus on standardizing Layer 7 and Layer 4 traffic management.
Recent updates include the promotion of TCP and UDP routes for cost-effective load balancing, the introduction of session persistence via the new Backend resource, and the graduation of HTTP route retries to standard status.
The project is actively expanding into AI-specific use cases through subgroups like Agent Networking, which governs Model Context Protocol (MCP) traffic, and by developing payload processing features to handle LLM routing and security guardrails.
Additionally, Gateway API now supports Cluster Trust Bundles for simplified TLS validation and offers an experimental Telemetry Policy API for observability.
To ensure portability and reliability, the maintainers have tightened conformance testing requirements, removing partial conformance levels in upcoming releases, and provided tools like "ingress-to-gateway" to assist users in migrating from legacy Ingress configurations.

# Main Points

|   # | Main point                                                                                                                                                                              |
| --: | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | Gateway API provides L7 functionalities with multiple resources designed for role-based permissions and portability, unlike the frozen Ingress API.                                     |
|   2 | The project aims to standardize features into a single stack of APIs for both north-south and east-west traffic, including Gateway for Mesh.                                            |
|   3 | Gateway API reached version 1.7 with over 30 implementations and 65 gaps addressed, focusing on standardizing community-requested features.                                             |
|   4 | Version 1.6 promoted TCP and UDP routes to support L4 cases, allowing port and protocol-based forwarding on a single IP to reduce load balancer costs.                                  |
|   5 | TLS route promotion in version 1.5 enables SNI-based traffic passing to backends without full traffic inspection.                                                                       |
|   6 | Port range support is currently not available, requiring one-by-one listener mapping for legacy services needing multiple ports.                                                        |
|   7 | The project is expanding into AI use cases, described as a layer above standard networking, to support protocol-aware agent traffic.                                                    |
|   8 | The Kubernetes agent tech networking subgroup focuses on governing agent traffic using protocols like MCP, filling the gap between L4 policies and protocol-aware needs.                |
|   9 | The Access Policy API, available as V1 Alpha 1, allows controlling which agents can call which MCP tools using identity-aware policies or custom authorization providers.               |
|  10 | Telemetry Policy API is experimental in Gateway API 1.7, enabling tracing observability with parameters like sampling rates and OpenTelemetry backend configuration.                    |
|  11 | Session persistence, an exception to load balancing, has been moved to the Backend resource in experimental status to improve discoverability and reduce API fragmentation.             |
|  12 | Backend resources now support in-cluster pod destinations by selecting pods via labels, bridging to endpoint slices for direct pod routing.                                             |
|  13 | Payload processing is being split into sub-gaps, including pre-routing filters, body routing mutation, and external callouts, to handle data modification and inspection.               |
|  14 | Pre-routing filters operate at the listener level before route selection, supporting strict ordering and external auth to drop traffic early and save compute resources.                |
|  15 | Cluster Trust Bundle support was introduced in version 1.7, allowing cluster-scoped X.509 trust anchors to be referenced for TLS validation without namespace-scoped ConfigMaps.        |
|  16 | HTTP route retries graduated to standard in version 1.7, masking transient failures by retrying connection errors and specific status codes within bounded attempts and timeouts.       |
|  17 | Conformance testing covers 78 features with over 170 test cases to ensure portability, with results publicly available on the Gateway API site.                                         |
|  18 | Conformance requirements are tightening in versions 1.7 and 1.8, removing the partial conformance level to enforce stricter implementation standards.                                   |
|  19 | Initiatives are underway to consolidate AI-related subgroups, such as the inference extension and agent networking, into a unified Gateway for AI Agents forum.                         |
|  20 | The community encourages users to try experimental features, open gap proposals, and implementers to submit conformance reports to drive standardization.                               |
|  21 | Teams migrating from Ingress API can use the "ingress-to-gateway" tool as a starting point, though provider-specific annotations may require manual mapping to Gateway API equivalents. |

# Video

[![Video thumbnail](https://img.youtube.com/vi/r98-8mKLO3g/hqdefault.jpg)](https://www.youtube.com/watch?v=r98-8mKLO3g)

[Watch on YouTube](https://www.youtube.com/watch?v=r98-8mKLO3g)
