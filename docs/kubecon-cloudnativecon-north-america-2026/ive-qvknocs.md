---
layout: default
title: "Volcano for the Agentic AI Era:... Ricardo Aravena, CNCF / Nunchux AI & Rainie Li, Pinterest"
nav_order: 246
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "This presentation introduces Volcano, a CNCF open-source project that enables the unified scheduling of training, inference, and agent workloads on a single Kubernetes cluster without requiring sep..."
resource: "https://www.youtube.com/watch?v=iVe-qvkNocs"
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

This presentation introduces Volcano, a CNCF open-source project that enables the unified scheduling of training, inference, and agent workloads on a single Kubernetes cluster without requiring separate scheduler stacks.
The system utilizes a sharding controller to dynamically allocate node shards between a batch scheduler for coordinated gang scheduling and an agent scheduler for latency-sensitive tasks, allowing for flexible resource handover based on configurable policies.
To address complex workload structures, Volcano implements multi-level gang scheduling and a hypernode topology model that ensures internal subgroups, such as tensor parallel workers or prefill/decode replicas, are placed within appropriate network domains for optimal performance.
The talk details integrations with ecosystem projects like KubeRay, Grove, and Katina, explaining how these controllers translate their specific replica and topology requirements into Volcano’s scheduling primitives.
Additionally, the presenters outline upcoming roadmap items, including role-based groups, cross-scheduler benchmarking frameworks, and support for diverse accelerator topologies, while emphasizing the importance of gang-aware preemption to minimize disruption to running jobs.

# Main Points

|   # | Main point                                                                                                                                                                         |
| --: | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | Volcano is a CNCF open-source project that enables running training, inference, and agent workloads on a single Kubernetes cluster without separate scheduler stacks.              |
|   2 | Training jobs require gang scheduling to ensure all tensor parallel workers start together and network topology awareness to optimize communication.                               |
|   3 | Inference workloads need group-level scheduling for prefill and decode roles to maintain network locality for data exchange like KV cache.                                         |
|   4 | Agent workloads prioritize low startup latency and bursty request handling, benefiting from warm runtimes or fast capacity allocation.                                             |
|   5 | Volcano uses a sharding controller to manage node shards, allowing dynamic handover of nodes between a batch scheduler and an agent scheduler based on configurable policies.      |
|   6 | Multi-level gang scheduling is implemented using pod groups and subgroups to ensure internal completeness of tensor parallel groups or inference replicas.                         |
|   7 | Hypernodes represent a network domain hierarchy, allowing workloads to specify placement constraints at different network tiers such as spine or leaf levels.                      |
|   8 | Gang-aware preemption evicts entire groups of pods rather than individual pods to prevent breaking running jobs and ensure new high-priority gangs fit within network constraints. |
|   9 | Pod group anti-affinity allows spreading separate replicas across different failure domains while keeping individual instance pods grouped together for resilience.                |
|  10 | Volcano integrates with ecosystem projects like Katerina, KubeRay, and Grove by translating their workload primitives into Volcano scheduling structures.                          |
|  11 | The Katerina integration maps serving roles to subgroups with specific network policies, while KubeRay uses worker group specs to define gang requirements.                        |
|  12 | Grove integration differs from KubeRay in how minimum replicas are interpreted, requiring careful mapping to avoid incorrect gang structures.                                      |
|  13 | A scheduling benchmark framework shipped with Volcano 1.15 measures scheduling latency and binding throughput using API server audit events and Prometheus.                        |
|  14 | Cross-scheduler benchmarks are designed to compare schedulers by fixing workload inputs and evaluating placement validity alongside latency.                                       |
|  15 | The roadmap includes role-based groups, topology-aware scheduling, and support for generic XPU topology beyond GPUs.                                                               |
|  16 | DRA (Dynamic Resource Allocation) integration is planned for bin packing, preemption, and reclaiming resource claims.                                                              |
|  17 | Volcano supports queue management, fair sharing, and preemption for resources like GPUs, CPUs, and memory.                                                                         |
|  18 | Topology-aware scheduling can handle specific hardware configurations like NVIDIA NVL72 racks by defining proximity constraints for workloads.                                     |
|  19 | Volcano does not handle node health monitoring or recovery; it relies on external tools like NVIDIA DCGM for node replacement and alerts.                                          |
|  20 | Multi-cluster support for workloads like Spark is under evaluation, with Volcano historically supporting Spark as a first-class citizen.                                           |
|  21 | Users are encouraged to engage with the Volcano community via GitHub and Slack to provide feedback and contribute to integrations.                                                 |

# Video

[![Video thumbnail](https://img.youtube.com/vi/iVe-qvkNocs/hqdefault.jpg)](https://www.youtube.com/watch?v=iVe-qvkNocs)

[Watch on YouTube](https://www.youtube.com/watch?v=iVe-qvkNocs)
