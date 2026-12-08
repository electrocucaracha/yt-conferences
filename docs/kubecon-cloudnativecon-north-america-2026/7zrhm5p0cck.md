---
layout: default
title: "Beyond Stateless vs Stateful: A Unified Workload API for Multi-Cluster... Ronak Nathani, LinkedIn"
nav_order: 332
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Ronak, who leads the compute platform team at LinkedIn, presents a composable system designed to address the limitations of traditional stateless and stateful workload APIs, which often force users..."
resource: "https://www.youtube.com/watch?v=7zrHM5P0cCk"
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

Ronak, who leads the compute platform team at LinkedIn, presents a composable system designed to address the limitations of traditional stateless and stateful workload APIs, which often force users to choose between mutually exclusive categories despite real-world applications existing on a spectrum.
To solve challenges such as single-cluster containment, rigid update strategies, and the need for multi-version support, LinkedIn developed a unified API framework comprising three core objects: a Revision for immutable pod specifications and persistence, a Workload for replica counts and update strategies, and a Workload Placement for cross-cluster distribution.
This architecture employs a hub-and-spoke model where a central hub captures user intent and dispatchers in spoke clusters propagate changes, ensuring that update strategies and disruption budgets are respected globally across the fleet rather than locally per cluster.
For stateful workloads, the system introduces a coordinator pattern that allows external shard managers to approve specific actions, such as leader-follower updates or partition moves, before the system proceeds, thereby supporting complex distributed database requirements.
Additionally, the platform implements stable pod identities to retain local NVMe storage across updates and uses a heartbeat mechanism to monitor spoke health, ensuring safety and availability even when individual clusters fail.

# Main Points

|   # | Main point                                                                                                                                                                                                                                         |
| --: | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | LinkedIn operates a Kubernetes fleet with 500,000 machines, 3,000+ applications, and 5 million+ containers, handling over 100,000 deployments weekly.                                                                                              |
|   2 | The platform exposes curated APIs for stateless and stateful workloads rather than raw Kubernetes interfaces, with 80% of CPU allocated by two custom resource definitions.                                                                        |
|   3 | Applications often exist on a spectrum between stateless and stateful, causing challenges when APIs force a binary classification and require migrations for changes in persistence or update strategies.                                          |
|   4 | Single-cluster containment limits application growth and requires out-of-band operations for scaling or cluster decommissioning, despite available compute in other clusters.                                                                      |
|   5 | Traditional stable and canary deployment models do not support the granular, step-by-step version ramping or multi-version concurrency desired by application owners, particularly for inference workloads.                                        |
|   6 | The team developed a composable system defining workloads through four independent components: pod spec, update strategy, persistence, and placement.                                                                                              |
|   7 | The system uses three core API objects: Revision (immutable pod spec and volume claims), Workload (replica counts, distribution, and update strategy), and Workload Placement (cluster assignment and replica percentages).                        |
|   8 | For stateful workloads, the platform uses a generic controller with a coordinator pattern, where an external shard manager approves changes before the system acts, replacing fixed-budget rolling updates.                                        |
|   9 | The architecture follows a hub-and-spoke model where the hub captures intent and spokes execute actions, using a custom payload API for propagation instead of the standard Work API to ensure single-object manifests and controlled lifecycles.  |
|  10 | A dispatcher controller in each spoke cluster pulls changes from the hub and applies them locally, while status is propagated back to the hub for aggregation, ensuring cluster-local controllers and fault isolation.                             |
|  11 | Workload Disruption Budgets replace standard Pod Disruption Budgets to enforce global eviction limits across clusters via an eviction webhook that checks the hub for available budget.                                                            |
|  12 | A heartbeat pattern monitors spoke cluster health, marking pods as unavailable if a spoke fails to respond, which can block rollouts to ensure safety.                                                                                             |
|  13 | Stable identities composed of shard indices and ordinals allow pods to retain Persistent Volume Claims and return to specific nodes with local NVMe storage during updates.                                                                        |
|  14 | The system supports automatic rescheduling of pods to new machines if a node is unavailable for a defined period, allowing workloads to rebuild data sets rather than waiting for hardware remediation.                                            |
|  15 | The platform supports diverse patterns including stateless apps, caches with local PVCs, and distributed databases, treating stateless and stateful as characteristics rather than API boundaries.                                                 |
|  16 | The team plans to open-source the system, noting that existing multi-cluster tools like Open Cluster Manager and Karmada do not provide the globally respected update strategies and disruption budgets required for true multi-cluster workloads. |

# Video

[![Video thumbnail](https://img.youtube.com/vi/7zrHM5P0cCk/hqdefault.jpg)](https://www.youtube.com/watch?v=7zrHM5P0cCk)

[Watch on YouTube](https://www.youtube.com/watch?v=7zrHM5P0cCk)
