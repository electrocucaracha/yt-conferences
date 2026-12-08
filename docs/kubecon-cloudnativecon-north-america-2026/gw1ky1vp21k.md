---
layout: default
title: "Anthropic’s Kubernetes Scheduler for Frontier AI: What Worked, What Broke - Decheng Dai, Anthropic"
nav_order: 322
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Dan from Entopic presents how the company builds a custom Kubernetes scheduler to manage large-scale machine learning workloads across multiple cloud providers and hardware types, including GPUs, T..."
resource: "https://www.youtube.com/watch?v=Gw1kY1vp21k"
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

Dan from Entopic presents how the company builds a custom Kubernetes scheduler to manage large-scale machine learning workloads across multiple cloud providers and hardware types, including GPUs, TPUs, and AWS Trainium.
The primary challenges addressed are gang scheduling, where all pods in a job must run simultaneously, and topology-aware scheduling, which requires fitting workloads into specific hardware grids like 2D or 3D TPU slices to optimize network performance.
To handle the complexity and scale of clusters with up to 65,000 nodes, Entopic developed a scheduler that treats jobs as atomic units rather than individual pods, significantly improving performance by reducing the number of scheduling iterations.
The architecture features a fast control loop that maintains sub-second to ten-second scheduling times, utilizes hot standby replicas for high availability and debugging, and employs a hierarchical view of network domains to unify different cloud networking architectures.
Key design optimizations include trimming API server objects to reduce memory usage, parallelizing node scoring, and reusing scoring results for identical jobs to maximize scalability.
Additionally, the system manages fragmentation through background repacking and avoids using the Kubernetes Queue due to its inability to understand complex topology semantics, instead relying on in-cluster pending workloads and eviction mechanisms to manage resource contention.

# Main Points

|   # | Main point                                                                                                                                                 |
| --: | ---------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | Entopic operates a large Kubernetes fleet across AWS, GCP, Azure, and XAI, supporting GPUs, Trainium, and TPUs with up to 65,000 nodes.                    |
|   2 | The custom scheduler addresses complex gang scheduling and topology-aware requirements that exceed default Kubernetes capabilities.                        |
|   3 | Two gang scheduling modes are supported: full gang for inference shards and replica-level gang for independent training pipelines.                         |
|   4 | TPU v5 topology is a 2D torus of 16x16 chips, requiring jobs to be scheduled as tight squares to fit within the grid.                                      |
|   5 | TPU v7 extends this to a 3D cube topology, allowing multiple cubes to be combined into larger slices or super slices for flexibility.                      |
|   6 | AWS Trainium nodes use a 2D torus topology, with paired hosts forming Ultra Servers that create a 4x4x4 3D topology for larger workloads.                  |
|   7 | Data center networking architectures are unified into a hierarchical tree structure where leaves represent TPU slices, Trainium servers, or GPU nodes.     |
|   8 | The scheduler runs a control loop that takes cluster snapshots, plans pending jobs by priority, and sends binding or eviction calls to the API server.     |
|   9 | Scheduling is performed at the job level rather than the pod level, significantly improving performance by reducing the number of scheduling iterations.   |
|  10 | Reliability is ensured through hot standby replicas that run planning logic without binding, allowing for rapid leader election and low downtime.          |
|  11 | Standby replicas can act as debug servers to simulate job scheduling and provide high-fidelity feedback on whether a job will fit in the cluster.          |
|  12 | The scheduler trims API server objects to reduce memory usage by 50-80% and speeds up processing by removing irrelevant fields.                            |
|  13 | A separate watcher process keeps cluster state in memory, allowing the scheduler to take snapshots via fast reference updates rather than full downloads.  |
|  14 | Node scoring is parallelized across CPU threads to handle the expensive computation of fitting jobs into topology-aware nodes.                             |
|  15 | Identical jobs are scored once and assigned subsets of nodes, providing a major scaling factor by reducing redundant scheduling work.                      |
|  16 | API server load is protected by minimizing writes, skipping non-essential annotations, and avoiding pod-level event logging for failed attempts.           |
|  17 | TPU slicing is managed internally via soft slicing to avoid API delays when changing job shapes and to work around broken nodes.                           |
|  18 | Hierarchical placement aligns training pipeline stages with data center network topology to maximize local traffic and improve training speed.             |
|  19 | Fragmentation is mitigated by packing workloads during scheduling and running background processes to defragment existing allocations over time.           |
|  20 | The Job Group concept, derived from Pod Groups, allows multiple related jobs to be gang-scheduled together for complex ML workflows.                       |
|  21 | The lack of transactional support in the Kubernetes API server complicates gang scheduling, as partial binding failures require manual eviction and retry. |
|  22 | The team avoids using the Kubernetes Queue due to its inability to understand complex topology and gang scheduling semantics.                              |
|  23 | Pending workloads are kept in the cluster rather than queued externally, allowing the scheduler to dynamically evict and reschedule as needed.             |
|  24 | Trainium slicing is supported for node counts of 1, 2, 4, 8, and 16, aligning with hardware constraints that do not support arbitrary numbers like 7.      |

# Video

[![Video thumbnail](https://img.youtube.com/vi/Gw1kY1vp21k/hqdefault.jpg)](https://www.youtube.com/watch?v=Gw1kY1vp21k)

[Watch on YouTube](https://www.youtube.com/watch?v=Gw1kY1vp21k)
