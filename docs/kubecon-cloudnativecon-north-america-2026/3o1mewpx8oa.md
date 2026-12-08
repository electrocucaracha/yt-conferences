---
layout: default
title: "One Workload to Rule Them All: Workload Aware Scheduling for... Andrey Velichkevich, Apple"
nav_order: 12
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Andre, a software engineer at Apple, presents a solution to critical scheduling challenges in Kubernetes for complex AI workloads, such as deadlocks, inefficient preemption, and topology blindness."
resource: "https://www.youtube.com/watch?v=3O1MewPx8oA"
youtube_stats:
  view_count: 0
  like_count: 5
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

Andre, a software engineer at Apple, presents a solution to critical scheduling challenges in Kubernetes for complex AI workloads, such as deadlocks, inefficient preemption, and topology blindness.
He introduces the Workload API and Pod Group API, which enable "gang scheduling" to ensure that all resources for a job are allocated together or not at all, thereby preventing partial execution and resource starvation.
The presentation details how these building blocks integrate with the KubeFlow Training Operator, allowing platform administrators to define hierarchical topology constraints and scheduling policies while providing data scientists with a simplified Python SDK that abstracts away Kubernetes complexity.
A live demonstration on a local cluster illustrates how enabling gang scheduling and topology constraints resolves deadlock scenarios and ensures optimal placement of distributed training jobs across data center racks.
Andre concludes by outlining the APIs current beta status in Kubernetes 1.37, its planned GA release in 1.40, and future enhancements like application-aware scheduling signals to improve cluster utilization and performance.

# Main Points

|   # | Main point                                                                                                                                                                             |
| --: | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | Andre, an Apple software engineer, presented work on Kubernetes core scheduling for AI workloads like training and inference.                                                          |
|   2 | The primary problem addressed is deadlock, where the default Kubernetes scheduler allocates pods individually, causing jobs to hang if resources are insufficient for the full group.  |
|   3 | AI workloads are complex, involving gang scheduling, MPI jobs with launchers and workers, and disaggregated inference with prefill and decode stages.                                  |
|   4 | Additional challenges include peaceful preemption of entire gangs, disconnected roles in hierarchical jobs, and topology blindness affecting gradient synchronization.                 |
|   5 | The Kubernetes community introduced a Workload API to make the scheduler workload-aware rather than pod-centric.                                                                       |
|   6 | Building blocks include a Workload API for static specifications and runtime objects like Pod Groups and Composite Pod Groups.                                                         |
|   7 | The Pod Group API defines directives such as scheduling policy for gang scheduling, constraints for topology, and disruption modes for preemption.                                     |
|   8 | Gang scheduling solves deadlocks by ensuring all pods in a group are placed together or not at all, using feasibility checks and minimum counts.                                       |
|   9 | Peaceful preemption is supported via two modes: single pod preemption and all-pod preemption for the entire group.                                                                     |
|  10 | Composite Pod Groups enable hierarchical scheduling for multi-layer workloads, using a minimum group count to determine admission.                                                     |
|  11 | KubeFlow Training integrates these APIs to provide a distributed AI platform supporting frameworks like PyTorch, JAX, and DeepSpeed.                                                   |
|  12 | The architecture separates personas: platform admins define runtimes and configurations, while scientists use a Python SDK to trigger jobs without understanding Kubernetes internals. |
|  13 | Topology integration in KubeFlow Training uses a three-level hierarchy representing zones, blocks, and racks for advanced compute systems.                                             |
|  14 | A live demo on a Kind cluster showed that default scheduling leads to deadlocks when capacity is insufficient for a full job.                                                          |
|  15 | Enabling gang scheduling via the Workload API prevented deadlocks by keeping the large job pending until resources were available for the smaller job.                                 |
|  16 | Scheduling constraints ensured jobs were placed within the same rack, optimizing for topology-aware performance.                                                                       |
|  17 | The Workload and Pod Group APIs are in beta in Kubernetes 1.37, with Composite Pod Groups expected in beta in 1.38 and GA in 1.40.                                                     |
|  18 | Integration with JobSet and LeaderWorkerSet is available for Pod Groups, with Composite Pod Group support planned for future releases.                                                 |
|  19 | Future work includes using application-reported metrics for backfill and smarter preemption decisions based on job completion time.                                                    |
|  20 | Collaboration with the Queue and Volcano communities is ongoing to align APIs and delegate topology scheduling to the Kubernetes scheduler.                                            |
|  21 | Health-aware topology is a future goal to account for hardware performance variations beyond static labels.                                                                            |
|  22 | The speaker encouraged community engagement through Slack channels, calls, and the recent VAST Summit to drive these features forward.                                                 |

# Video

[![Video thumbnail](https://img.youtube.com/vi/3O1MewPx8oA/hqdefault.jpg)](https://www.youtube.com/watch?v=3O1MewPx8oA)

[Watch on YouTube](https://www.youtube.com/watch?v=3O1MewPx8oA)
