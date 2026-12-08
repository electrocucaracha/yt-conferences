---
layout: default
title: "WG-Workload Aware Scheduling:... Kevin Hannon, Andrey Velichkevich, Heba Elayoty & Matt Matejczyk"
nav_order: 21
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "The Workload Hour Scheduling working group was established to address the limitations of core Kubernetes, which historically only scheduled individual pods, by introducing native support for tightl..."
resource: "https://www.youtube.com/watch?v=8gS3ALQ0U2A"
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

The Workload Hour Scheduling working group was established to address the limitations of core Kubernetes, which historically only scheduled individual pods, by introducing native support for tightly coupled AI workloads that require gang scheduling, topology-aware placement, and workload-boundary preemption.
The group’s core architectural model consists of three APIs: the Workload API for static scheduling intent, the Pod Group API for runtime pod collections, and the Composite Pod Group API for hierarchical structures, enabling complex scenarios like Leader Worker Sets to be scheduled atomically across specific zones and racks.
Recent releases have seen significant progress, with key features promoted to beta in Kubernetes 1.37 and 1.38, including multi-level topology awareness, shared DRA resource claims, and the introduction of a scheduling library that allows external systems like Queue and auto-scalers to utilize the same placement logic as the core scheduler.
Ecosystem integration is expanding rapidly, with the Job controller serving as the first adopter and other controllers such as Job Set, Leader Worker Set, and Train Jobs actively integrating these building blocks to eliminate fragmented, non-standard scheduling implementations.
The group aims to graduate all core APIs and capabilities to General Availability in Kubernetes 1.39, while continuing to enhance ecosystem support and exploring post-GA features like preferred topology and advanced disruption handling.

# Main Points

|   # | Main point                                                                                                                                                                                                                          |
| --: | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | The workload hour scheduling working group was formed to provide core Kubernetes APIs for gang scheduling, topology-aware placement, and workload-boundary preemption, addressing fragmentation caused by external schedulers.      |
|   2 | The core architectural model consists of three APIs: Workload for static scheduling intent, PodGroup for runtime pod grouping, and CompositePodGroup for hierarchical grouping of other groups.                                     |
|   3 | The charter distinguishes core responsibilities, such as placing workloads within a cluster, from ecosystem responsibilities, ensuring workload controllers and queuing systems integrate with rather than replace core scheduling. |
|   4 | In Kubernetes 1.36, the workload template was separated from runtime pod groups, gang scheduling moved to the pod group model, and single-level topology-aware scheduling and preemption were introduced.                           |
|   5 | Kubernetes 1.37 promoted core APIs, preemption, and DRA integration to beta, introduced the CompositePodGroup for hierarchy, and began integrating multiple controllers using the workload library.                                 |
|   6 | Kubernetes 1.38 focuses on hardening ecosystem end-to-end performance, promoting multi-level topology-aware scheduling and CompositePodGroup to beta, and introducing alpha integration with the deployment controller.             |
|   7 | Multi-level topology-aware scheduling allows composite pod groups to enforce zone-level constraints for the parent and rack-level constraints for child groups, ensuring the entire tree is scheduled atomically.                   |
|   8 | Workload-aware preemption now uses the same placement algorithm as standard scheduling, allowing the scheduler to evict pods to fit a workload while honoring its boundaries.                                                       |
|   9 | DRA integration in 1.36 established the pod group as the replication unit for resource claims, removing the previous 256-entry per-pod limit by sharing claims across the group.                                                    |
|  10 | The building blocks API defines minimum requirements for scheduling policy, constraints, disruption mode, and resource claims to standardize controller integration.                                                                |
|  11 | The workload builder library provides common utilities for defaulting configurations, feature gating, naming, and validation, reducing implementation overhead for both in-tree and out-of-tree controllers.                        |
|  12 | The schedule library acts as a read-only, in-memory scheduler that allows external systems like Queue and auto-scalers to simulate scheduling decisions using the same logic as the core kube-scheduler.                            |
|  13 | Ecosystem integration examples include the Job controller declaring scheduling intent directly, and complex controllers like JobSet and LeaderWorkerSet using composite pod groups for nested scheduling requirements.              |
|  14 | The path to GA in Kubernetes 1.39 involves graduating all core APIs and scheduling capabilities to GA status, while continuing to harden performance and algorithm optimality.                                                      |
|  15 | Post-GA plans include exploring support for tasks, preferred and non-label-based topology, reservation support, and more generic disruption handling beyond current preemption mechanisms.                                          |
|  16 | The working group maintains bi-weekly meetings for North America and APEC regions and encourages community participation through Slack to advance workload-aware scheduling in core Kubernetes.                                     |

# Video

[![Video thumbnail](https://img.youtube.com/vi/8gS3ALQ0U2A/hqdefault.jpg)](https://www.youtube.com/watch?v=8gS3ALQ0U2A)

[Watch on YouTube](https://www.youtube.com/watch?v=8gS3ALQ0U2A)
