---
layout: default
title: "Breaking the O(n²) Wall: Pub/Sub Federation for Istio... Zhewei Hu & Jack Ma, Microsoft"
nav_order: 51
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: 'Jack and Joway from the Microsoft Azure AKS team present a solution to the significant scalability challenges of multi-cluster service mesh, specifically addressing the "N-squared" connection overh...'
resource: "https://www.youtube.com/watch?v=GVZBlDMM9bg"
youtube_stats:
  view_count: 0
  like_count: 3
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

Jack and Joway from the Microsoft Azure AKS team present a solution to the significant scalability challenges of multi-cluster service mesh, specifically addressing the "N-squared" connection overhead and high memory consumption inherent in the traditional remote watch approach.
They introduce a new pub/sub federation architecture where each Istio control plane instance communicates only with its local API server and a shared pub/sub broker, reducing the required connections to a linear "N" scale and eliminating the need for cross-cluster kubeconfig credentials.
Scale tests comparing the two approaches across up to 100 clusters demonstrated that the new method maintains similar propagation latency for service creation and deletion while significantly reducing Istio control plane memory usage, requiring less than 1 GB compared to nearly 2.5 GB for the remote watch approach.
The solution relies on propagating only minimal metadata, such as global scoped services and network gateways, to the broker, ensuring that workload churn does not impact message size or performance.
Additionally, the team addressed reliability concerns by implementing incremental updates with periodic full snapshots and confirmed that the approach remains effective even in cross-region scenarios, offering a robust and efficient alternative for managing large-scale multi-cluster environments.

# Main Points

|   # | Main point                                                                                                                                                       |
| --: | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | Jack and Joway from the Microsoft Azure AKS team presented challenges and solutions for multi-cluster service mesh.                                              |
|   2 | Scaling from one to multiple clusters increases the number of required watches from one to N squared, creating significant overhead.                             |
|   3 | With 100 clusters, the remote watch approach requires 10,000 connections, leading to high memory and CPU usage for Istio control planes.                         |
|   4 | Managing peer-to-peer connections across many clusters complicates platform operations using tools like Terraform or CI/CD pipelines.                            |
|   5 | The proposed solution uses a shared pub/sub broker to reduce connections from N squared to N.                                                                    |
|   6 | In this model, each Istio control plane only connects to its own API server and the shared broker.                                                               |
|   7 | Local cluster information, such as global scoped services and network gateways, is published to the broker for other clusters to subscribe to.                   |
|   8 | This approach eliminates the need for kubeconfig credentials to connect to peer cluster API servers.                                                             |
|   9 | Adding a new cluster is simplified, requiring only one connection to its local API server and one to the shared broker.                                          |
|  10 | The shared broker must support pub/sub fan-out, allowing any compatible tool to be used.                                                                         |
|  11 | Scale tests compared the remote watch approach with the pub/sub federation approach across 10 to 100 clusters.                                                   |
|  12 | Each test cluster contained 100 global scoped services with four workloads each, totaling 40,000 workloads at 100 clusters.                                      |
|  13 | Propagation latency for service creation and deletion showed no significant difference between the two approaches.                                               |
|  14 | CPU usage was comparable, with the pub/sub approach performing slightly better at lower cluster counts and similar results at 100 clusters.                      |
|  15 | Memory usage was significantly lower for the pub/sub approach, requiring less than 1 GB compared to nearly 2.5 GB for the remote watch approach at 100 clusters. |
|  16 | The memory reduction occurs because the pub/sub approach only propagates concise metadata rather than fetching full peer cluster state.                          |
|  17 | Cross-region testing showed that the pub/sub approach remains effective even when the broker and clusters are in different regions.                              |
|  18 | The solution filters events to propagate only global scoped services and network gateways, avoiding unnecessary data transfer.                                   |
|  19 | Reliability is ensured through incremental event updates and a full snapshot of global services every minute to catch any missed changes.                        |
|  20 | Workload churn does not significantly impact the size of information sent to the broker since only service and gateway metadata are shared.                      |
|  21 | The Istio east-west gateway architecture is preferred over external load balancers for native multi-cluster traffic management.                                  |
|  22 | The solution is based on the new multi-primary mode and does not rely on sidecar proxies.                                                                        |

# Video

[![Video thumbnail](https://img.youtube.com/vi/GVZBlDMM9bg/hqdefault.jpg)](https://www.youtube.com/watch?v=GVZBlDMM9bg)

[Watch on YouTube](https://www.youtube.com/watch?v=GVZBlDMM9bg)
