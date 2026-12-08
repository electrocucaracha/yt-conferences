---
layout: default
title: "WG-Batch Updates: What’s New and What Is Next? - Amy Chen, Yuki Iwai & Marcin Wielgus"
nav_order: 72
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "The Kubernetes Batch Working Group presented updates on its core projects, Queue, Job, and JobSet, highlighting significant advancements in resource management and scheduling efficiency."
resource: "https://www.youtube.com/watch?v=M973ON36rxI"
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

The Kubernetes Batch Working Group presented updates on its core projects, Queue, Job, and JobSet, highlighting significant advancements in resource management and scheduling efficiency.
For Queue, key new features include concurrent admission, which allows workloads to dynamically migrate to cheaper reserved capacity when available, and configurable preemption, enabling fine-grained control over priority and fragmentation to optimize cluster utilization.
Additionally, the introduction of the Dynamic Quota Orchestrator (DQO) automates quota synchronization with actual cluster capacity, eliminating the need for manual adjustments as nodes or worker clusters scale, while topology-aware spreading ensures high availability for inference workloads by distributing capacity across multiple racks.
The Job and JobSet projects also saw progress, with Job moving toward GA for scheduling fields and JobSet introducing elastic scaling and in-place restart capabilities to improve the management of distributed AI and HPC workloads.
Finally, the group emphasized the integration of a shared scheduler library to align Queue’s admission logic with the core Kubernetes scheduler, ensuring more accurate resource binding and reducing pending states caused by scheduling mismatches.

# Main Points

|   # | Main point                                                                                                                                                                         |
| --: | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | The Batch Working Group focuses on running batch tasks like machine learning training and performance computing in Kubernetes clusters.                                            |
|   2 | Queue is the primary project, providing quota management, workload-level admission, and topology-aware scheduling for shared resources.                                            |
|   3 | Queue has experienced significant growth, with 54 releases in the last year and a doubling of pull requests, issues, and contributors.                                             |
|   4 | Concurrent admission allows workloads to target multiple resource flavors simultaneously, enabling migration to cheaper reserved capacity when it becomes available.               |
|   5 | Configurable preemption introduces flexible policies to define who can preempt whom under specific conditions, addressing quota fragmentation and priority inversion.              |
|   6 | Topology-aware spreading enables inference workloads to be distributed across multiple racks or zones to reduce outage risk while maintaining performance.                         |
|   7 | Dynamic Quota Orchestrator (DQO) automatically syncs nominal quota with actual cluster capacity, eliminating the need for manual updates when nodes or clusters change.            |
|   8 | DQO uses capacity providers to discover real-time resources and distributes them based on user-defined ratios, with node pool and multi-queue providers targeted for version 0.21. |
|   9 | Partial scale up allows elastic jobs to admit only the additional capacity that is currently available, rather than waiting for the entire requested increase to fit.              |
|  10 | Version 0.20 dropped the v1beta1 API, requiring users to run migration scripts before upgrading to ensure object compatibility.                                                    |
|  11 | Wait for pods ready is now enabled by default, ensuring all pods reach running status before the workload is considered ready.                                                     |
|  12 | Multi-queue orchestrated preemption has graduated to beta, allowing the manager cluster to coordinate preemption across worker clusters to avoid unnecessary evictions.            |
|  13 | The incremental dispatcher now respects the order of listed clusters and supports batch size configuration to control spillover to cloud resources.                                |
|  14 | Topology-aware scheduling now supports replacing multiple failed nodes in a single cycle and multi-layer slices for nested topology constraints.                                   |
|  15 | Job API updates include Work With Job moving to Alpha 2 in Kubernetes 1.37 and changing part resources for suspended jobs becoming GA in 1.38.                                     |
|  16 | Job Set version 0.12 introduced in-place restart, sidecar container mode, and elastic scaling, while version 0.13 added restart tracking and time limits.                          |
|  17 | Gang scheduling integration ensures distributed jobs start only when all required parts are scheduled, preventing resource deadlock and inefficient quota holding.                 |
|  18 | Queue is integrating a shared scheduler library to replace handwritten node checks, aiming for deep integration in version 0.21 to align with Kubernetes scheduler plugins.        |
|  19 | The community is encouraged to contribute new capacity providers for DQO, such as those for DRA device inventory and time-based reservations.                                      |
|  20 | Queue maintains a rapid release cadence with patch releases every two weeks and minor releases every two months to meet evolving AI and ML workload needs.                         |

# Video

[![Video thumbnail](https://img.youtube.com/vi/M973ON36rxI/hqdefault.jpg)](https://www.youtube.com/watch?v=M973ON36rxI)

[Watch on YouTube](https://www.youtube.com/watch?v=M973ON36rxI)
