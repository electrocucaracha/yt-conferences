---
layout: default
title: "From Load Balancer Sprawl to Multicluster Service... Vincent Cheng & Gaurav Nanda, Databricks"
nav_order: 347
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Databricks engineers Goram Nanda and Vincent describe the evolution of their cross-cluster communication infrastructure, moving from managing hundreds of individual cloud load balancers to implemen..."
resource: "https://www.youtube.com/watch?v=7GnsK9ZPFCQ"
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

Databricks engineers Goram Nanda and Vincent describe the evolution of their cross-cluster communication infrastructure, moving from managing hundreds of individual cloud load balancers to implementing direct pod-to-pod routing.
Initially, teams relied on load balancers or a shared service-to-service proxy to connect services across Kubernetes clusters, but these approaches introduced significant maintenance overhead, additional latency hops, and shared failure risks.
To solve this, the team leveraged Cilium Cluster Mesh to establish direct network connectivity between clusters without proxies, while extending their custom Endpoint Discovery Service (EDS) to handle service discovery across cluster boundaries.
They decoupled the discovery stack from the connectivity stack to prevent partial failures from amplifying, using the XDS protocol to synchronize endpoint metadata between EDS instances with sub-second latency.
This architecture allows developers to call remote services transparently using standard naming conventions, achieving the same performance and routing capabilities as intra-cluster calls while maintaining high availability and scalability.

# Main Points

|   # | Main point                                                                                                                                                                              |
| --: | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | Databricks operates over 2,000 Kubernetes clusters across AWS, Azure, and GCP, requiring standardized cross-cluster communication.                                                      |
|   2 | Initial cross-cluster calls relied on cloud load balancers, creating significant configuration, maintenance, and scaling overhead for product teams.                                    |
|   3 | A shared service-to-service proxy was implemented to reduce load balancer count, but introduced extra latency hops, shared failure risks, and complex troubleshooting.                  |
|   4 | Intra-cluster direct routing uses a custom Endpoint Discovery Service (EDS) that provides per-request load balancing, zone affinity, and adaptive routing without intermediate proxies. |
|   5 | Cross-cluster direct routing requires non-overlapping pod IP ranges, network peering, and a method to map remote pod IPs to specific nodes.                                             |
|   6 | The team selected Cilium Cluster Mesh to handle cross-cluster connectivity by syncing node-to-pod CIDR mappings and encapsulating traffic via VXLAN.                                    |
|   7 | Native Cilium Global Services were insufficient because they balance per connection rather than per request and do not integrate with Databricks' client library expectations.          |
|   8 | EDS was initially configured to read discovery data from Cilium's ConfigMap, but this created a failure mode where stale or empty data could propagate to clients.                      |
|   9 | To decouple failure domains, EDS was modified to act as an independent discovery mesh, syncing endpoint data directly between clusters using the XDS protocol.                          |
|  10 | Optimizations for EDS-to-EDS synchronization include sending initial full snapshots followed by incremental updates to minimize bandwidth and latency.                                  |
|  11 | Redundant connections between EDS instances use a mix of load balancer bootstrap and direct pod connectivity to ensure stability and avoid full snapshot resends.                       |
|  12 | Testing with 5 million endpoints and 100 clusters demonstrated sub-second propagation, with P99 latency at 20 milliseconds and P999 at 200 milliseconds.                                |
|  13 | The final solution allows developers to call cross-cluster services transparently using standard service names, maintaining direct pod-to-pod connectivity.                             |
|  14 | Future work includes improving eventual consistency, enhancing client-side robustness against gray failures, and extending the mesh beyond regional boundaries.                         |
|  15 | Key takeaways include the benefits of separating connectivity and discovery stacks, validating input source correctness, and integrating open-source tools with custom control planes.  |

# Video

[![Video thumbnail](https://img.youtube.com/vi/7GnsK9ZPFCQ/hqdefault.jpg)](https://www.youtube.com/watch?v=7GnsK9ZPFCQ)

[Watch on YouTube](https://www.youtube.com/watch?v=7GnsK9ZPFCQ)
