---
layout: default
title: "SIG Autoscaling Project Updates - Jack Francis, Jason Deal, Heba Elayoty & Kuba Tużnik"
nav_order: 243
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "This KubeCon session provides an overview of the Kubernetes SIG Auto-scaling projects, highlighting recent updates to Carpenter, Cluster Autoscaler, and the introduction of new APIs for capacity ma..."
resource: "https://www.youtube.com/watch?v=nx1upG8ezWI"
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

This KubeCon session provides an overview of the Kubernetes SIG Auto-scaling projects, highlighting recent updates to Carpenter, Cluster Autoscaler, and the introduction of new APIs for capacity management.
Jason from AWS details Carpenter’s enhancements, including support for Dynamic Resource Allocation (DRA) to enable scale-from-zero for GPU workloads, a new "balanced consolidation" mode that optimizes cost while minimizing pod disruption, and improved node repair capabilities that respect voluntary disruption controls.
Kuba from Microsoft discusses the development of the Capacity Buffer and Capacity Quota APIs, which allow users to define flexible headroom and upper bounds for cluster scaling, and announces a significant architectural shift where Cluster Autoscaler is being decomposed into a core repository with independent provider projects to allow for faster release cycles.
Heba from the Workload Aware Scheduling Working Group explains how scheduler-driven auto-scaling aims to resolve the "split brain" problem by allowing the scheduler to make binding decisions for grouped workloads, ensuring that capacity is provisioned only when it fits the specific requirements of the entire job rather than individual pods.
The session concludes with a deep dive into the Scheduler-Driven Auto-Scaling (SDA) initiative, a major redesign where the scheduler drives provisioning decisions via new core APIs, eliminating the need for autoscalers to simulate scheduling and thereby solving issues related to prediction accuracy, maintenance overhead, and ecosystem integration.

# Main Points

|   # | Main point                                                                                                                                                                                        |
| --: | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | The SIG Auto-scaling team oversees Cluster Auto-scaler, Carpenter, HPA, VPA, and Node Resizer, while formally deprecating the balancer project.                                                   |
|   2 | Carpenter v1.14 introduced upstream Dynamic Resource Allocation (DRA) support, enabling scale-from-zero for GPU and EFA drivers via AWS and EKS providers.                                        |
|   3 | A new balanced consolidation mode in Carpenter optimizes cost by trading off pod disruption percentages against savings to minimize churn for stateful workloads.                                 |
|   4 | Node repair capabilities in Carpenter have been enhanced to include voluntary disruption controls, reboot options, and capacity-constrained termination strategies.                               |
|   5 | The Capacity Buffer API (v1 beta 1) allows users to declare additional node headroom for warm or cold capacity, supported by both Carpenter and Cluster Auto-scaler.                              |
|   6 | The Capacity Quota API (v1 beta 1) enables flexible upper bounds for cluster capacity using node selectors, zones, or hardware families, supported in Cluster Auto-scaler since v1.36.            |
|   7 | Cluster Auto-scaler is undergoing a core-provider decomposition, splitting providers into independent repositories to allow self-managed release velocities.                                      |
|   8 | Workload Aware Scheduling (WAS) aims to solve scheduling conflicts by ensuring groups of pods run together or not at all, preventing partial scheduling and unnecessary costs.                    |
|   9 | WAS helps the autoscaler provision nodes in specific locations, such as the correct rack, to ensure workload compatibility and reduce wasted capacity.                                            |
|  10 | The scheduler library project encapsulates scheduling logic to provide snapshot simulation capabilities for admission control and autoscaling decisions.                                          |
|  11 | Scheduler Driven Auto-scaling (SDA) addresses the split-brain problem where autoscalers and schedulers independently reason about pod placement, leading to prediction errors.                    |
|  12 | SDA proposes a new architecture where the autoscaler publishes potential capacity and the scheduler issues node claims, eliminating the need for the autoscaler to simulate scheduling.           |
|  13 | This redesign aims to make node autoscaling a first-class citizen in Kubernetes by introducing core APIs that integrate scheduling and provisioning.                                              |
|  14 | The SDA effort is a major project estimated to take one to two years, focusing on achieving feature parity and performance while integrating new scheduling features like DRA and WAS.            |
|  15 | Node consolidation strategies will remain with the autoscaler but will utilize the scheduler library via APIs to accurately predict pod rescheduling outcomes.                                    |
|  16 | Both Cluster Auto-scaler and Carpenter continue to see adoption, serving different user preferences for stability versus optimization, with potential future convergence of their core functions. |

# Video

[![Video thumbnail](https://img.youtube.com/vi/nx1upG8ezWI/hqdefault.jpg)](https://www.youtube.com/watch?v=nx1upG8ezWI)

[Watch on YouTube](https://www.youtube.com/watch?v=nx1upG8ezWI)
