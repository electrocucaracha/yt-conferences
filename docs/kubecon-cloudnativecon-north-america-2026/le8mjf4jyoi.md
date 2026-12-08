---
layout: default
title: "KAI Scheduler: What's New & What's Next in AI Workload Orchestration - Omri Cohen, NVIDIA"
nav_order: 317
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Amri Cohen, a maintainer of the Kai scheduler and software engineer at NVIDIA, presents the Kai scheduler as a Kubernetes-based solution designed to optimize resource utilization for complex AI wor..."
resource: "https://www.youtube.com/watch?v=Le8Mjf4jYOI"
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

Amri Cohen, a maintainer of the Kai scheduler and software engineer at NVIDIA, presents the Kai scheduler as a Kubernetes-based solution designed to optimize resource utilization for complex AI workloads within shared clusters.
The scheduler addresses the challenges of expensive hardware and diverse team needs by implementing a hierarchical queue structure that allows organizations to model their structure, guarantee resources, and enable borrowing of idle capacity between teams.
Kai enhances AI workload placement through features such as hierarchical gang scheduling, network topology awareness, GPU fraction support, NUMA awareness, and bin packing to reduce resource fragmentation.
Looking ahead, the project’s roadmap includes advanced capabilities like time limits, backfill, compute fractions for GPUs, sophisticated defragmentation algorithms, and node assignments to queues to ensure resource availability in highly contended environments.
Cohen encourages interested users to explore the project’s repository for a quick start, engage with the community on CNCF Slack, or attend upcoming meetings and the project pavilion.

# Main Points

|   # | Main point                                                                                                                       |
| --: | -------------------------------------------------------------------------------------------------------------------------------- |
|   1 | Amri Cohen is a maintainer of the Kai scheduler project and a software engineer at NVIDIA.                                       |
|   2 | AI workloads are complex, often involve multiple teams sharing expensive resources, and require topology awareness.              |
|   3 | Colocateing different workloads allows for resource reuse, such as using inference resources for training during off-peak hours. |
|   4 | Kai is a Kubernetes scheduler that integrates with existing Kubernetes APIs, frameworks, and auto-scalers.                       |
|   5 | Users opt in to the Kai scheduler by specifying the scheduler name in the pod spec.                                              |
|   6 | Kai supports a hierarchical queue structure that can model organizational structures and resource division between teams.        |
|   7 | Resource allocation models include guaranteed resources, weighted allocation, strict prioritization, or combinations of these.   |
|   8 | Queues can borrow idle resources from each other to improve sharing between teams.                                               |
|   9 | Kai implements time-based fairness, where queues with recent high utilization receive priority in future allocations.            |
|  10 | Fairness is applied across GPUs, CPUs, and memory resources.                                                                     |
|  11 | Kai supports hierarchical gangs to optimize placement of workloads with different pod groups and weights.                        |
|  12 | The scheduler is aware of network topology requirements, supporting both strict and preferred constraints.                       |
|  13 | Kai supports GPU fractions through integration with Hami and NVIDIA GPU fractions.                                               |
|  14 | NUMA awareness is supported to optimize resource usage within nodes.                                                             |
|  15 | Bin packing is implemented to decrease resource fragmentation in the cluster.                                                    |
|  16 | The roadmap includes support for time limits, reservation, and backfill mechanisms.                                              |
|  17 | Future plans include compute fractions for GPUs to divide compute resources between pods.                                        |
|  18 | Advanced topology placement features are planned, such as balanced or bin-packed topology spread.                                |
|  19 | Cluster defragmentation algorithms will be improved for better fragmentation prevention.                                         |
|  20 | Node assignments to queues will be supported to guarantee resource availability in contended clusters.                           |
|  21 | A quick start guide allows users to check out the scheduler in five minutes.                                                     |
|  22 | Users can engage with the project via the CNCF Slack channel, bi-weekly Monday meetings, or the project pavilion.                |

# Video

[![Video thumbnail](https://img.youtube.com/vi/Le8Mjf4jYOI/hqdefault.jpg)](https://www.youtube.com/watch?v=Le8Mjf4jYOI)

[Watch on YouTube](https://www.youtube.com/watch?v=Le8Mjf4jYOI)
