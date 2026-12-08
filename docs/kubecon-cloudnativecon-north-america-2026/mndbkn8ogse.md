---
layout: default
title: "From Bearer Tokens to Mesh-Native mTLS: Modernizing... Zachary Schwartz & Yair Temkin, Coinbase"
nav_order: 324
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Coinbase presented a case study on modernizing service identity by migrating from a legacy, AWS-coupled JWT authentication system to a SPIRE-based solution, achieving 70% less CPU usage and 50ms lo..."
resource: "https://www.youtube.com/watch?v=MnDbkN8OGSE"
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

Coinbase presented a case study on modernizing service identity by migrating from a legacy, AWS-coupled JWT authentication system to a SPIRE-based solution, achieving 70% less CPU usage and 50ms lower latency across their 79 production Kubernetes clusters.
The migration, which reached 100% adoption, leveraged SPIRE agents and auth sidecars to provide short-lived identities, improved observability, and centralized management, significantly reducing the developer burden compared to the previous homegrown system.
Key challenges addressed included supporting non-Go services, managing service dependency graphs for safe cutover, and resolving container startup ordering issues using Kubernetes native sidecars.
Looking ahead, Coinbase is transitioning to an ambient mesh architecture using Istio’s Ztunnel to enforce end-to-end mTLS, aiming to eliminate per-workload JWT validation overhead and support fine-grained authorization policies for ingress, pod-to-pod, and future egress traffic.
This shift allows for language-agnostic security, better isolation via separate trust domains, and the eventual deprecation of auth sidecars, while maintaining support for both X.509 and JWTs to accommodate legacy systems.

# Main Points

|   # | Main point                                                                                                                                                            |
| --: | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | Coinbase operates 79 production Kubernetes clusters supporting over 4,000 services and handling approximately 500,000 requests per second.                            |
|   2 | The legacy service authentication system was tightly coupled to AWS, limited to the US East 1 region, and restricted to JWTs, lacking X.509 support.                  |
|   3 | The legacy system was deprecated on March 28, 2025, due to high evolution costs, poor developer experience, and regional limitations.                                 |
|   4 | Coinbase migrated to a SPIRE-based solution to achieve cloud portability, support short-lived identities, and enable X.509 compatibility for the ambient mesh.        |
|   5 | The new SPIRE-based system achieved a 70% reduction in CPU usage and an average latency reduction of 50 milliseconds compared to the legacy system.                   |
|   6 | SPIRE agents run as daemons to fetch workload identities, allowing services to authenticate via gRPC interceptors with minimal code changes.                          |
|   7 | The migration utilized an auth sidecar approach to manage transitions centrally, avoiding the need for numerous pull requests across individual service repositories. |
|   8 | Coinbase achieved 100% adoption of the new service identity solution, with all services migrated off the legacy system.                                               |
|   9 | Challenges included supporting non-Go languages, handling services with outdated auth libraries, and managing the long tail of adoption for edge cases.               |
|  10 | Lambda identities were not supported on SPIRE, requiring the migration of legacy services off Lambda as part of the transition.                                       |
|  11 | Service dependency graphs were maintained to ensure all callers used SPIRE tokens before flipping services off the legacy system.                                     |
|  12 | Centrally managing the migration allowed the platform team to move faster by avoiding manual updates in every service repository.                                     |
|  13 | New services were forced onto the new system by default to prevent the legacy system from growing further during the migration.                                       |
|  14 | Kubernetes native sidecars were used to resolve container startup ordering issues where init containers started before the auth sidecar.                              |
|  15 | Bursts of requests from new pods overwhelmed SPIRE agents, which was mitigated by tuning caching and disabling unnecessary selectors.                                 |
|  16 | The future roadmap includes adopting the ambient mesh to enable full end-to-end mTLS between clients and services.                                                    |
|  17 | Ingress improvements involve centralized JWT validation at the gateway level to reclaim CPU usage from individual workloads.                                          |
|  18 | Pod-to-pod communication will use Ztunnel to auto-enforce mTLS, expanding service-level policies to support caller-to-caller authorization.                           |
|  19 | Egress improvements aim to remove per-workload JWT creation requirements by upgrading cross-cluster connections to mTLS.                                              |
|  20 | Authorization policies will support both X.509 and JWTs to accommodate legacy systems while moving toward X.509 standards.                                            |
|  21 | SPIRE servers are deployed outside Kubernetes using a nested architecture to shard load and improve resiliency across clusters.                                       |
|  22 | Service owners maintain lists of allowed callers, which are repurposed for authorization policies in the new system.                                                  |
|  23 | Coinbase primarily relies on authorization policies for L4 and L7 security, managing these resources as a platform rather than per-service.                           |
|  24 | The company plans to stay within the Istio ingress gateway ecosystem in the short term while re-evaluating options like K Gateway.                                    |

# Video

[![Video thumbnail](https://img.youtube.com/vi/MnDbkN8OGSE/hqdefault.jpg)](https://www.youtube.com/watch?v=MnDbkN8OGSE)

[Watch on YouTube](https://www.youtube.com/watch?v=MnDbkN8OGSE)
