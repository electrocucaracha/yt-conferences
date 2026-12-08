---
layout: default
title: "Quota Isn't Enough: Topology Aware Scheduling on Modern... Amy Chen, CoreWeave & JJ Jordan, Cohere"
nav_order: 27
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "This presentation by CoreWeave engineers explains the critical importance of topology-aware scheduling for NVIDIA NVL72 hardware, where the 72-GPU rack forms a single high-speed NVLink domain that ..."
resource: "https://www.youtube.com/watch?v=_njXLk28JT0"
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

This presentation by CoreWeave engineers explains the critical importance of topology-aware scheduling for NVIDIA NVL72 hardware, where the 72-GPU rack forms a single high-speed NVLink domain that is 18 times faster than inter-rack InfiniBand connections.
The speakers highlight that standard Kubernetes schedulers ignore this physical topology, often scattering jobs across racks and causing severe performance bottlenecks due to slow network traffic, a problem exacerbated by the fact that racks typically provide 72 GPUs while training jobs prefer power-of-two allocations like 64.
To solve this, they utilize the open-source Kubernetes scheduler extension Queue (Q) with topology-aware scheduling, which allows users to define job shapes and placement preferences (required, preferred, or unconstrained) to ensure workloads stay within optimal NVLink domains.
The talk details several production challenges and solutions, including preventing HPC verification pods from blocking customer jobs, implementing node hot-swapping to minimize restart times during hardware failures, and managing cluster fragmentation where aggregate free capacity exists but is scattered across racks.
Finally, they introduce mechanisms like configurable preemption and temporary stop-gap controllers to clear fragmented racks for high-priority "hero" workloads, ensuring that the most critical training jobs can secure the contiguous, high-bandwidth resources they require despite the inherent entropy of a busy cluster.

# Main Points

|   # | Main point                                                                                                                                            |
| --: | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | NVL 72 hardware creates a sharp performance cliff between the rack-internal NVLink domain and the slower inter-rack network.                          |
|   2 | The default Kubernetes scheduler places pods individually without considering topology, leading to scattered jobs and significant performance loss.   |
|   3 | Topology-aware scheduling in Queue ensures jobs are placed as whole units within specific hardware boundaries to maximize speed.                      |
|   4 | Bandwidth within an NVL 72 rack is 900 GB/s via NVLink, while inter-rack InfiniBand is only 50 GB/s, an 18x difference.                               |
|   5 | Uneven GPU distribution across racks forces all-reduce operations to use the slow network in every round, drastically reducing throughput.            |
|   6 | A single rack contains 72 GPUs, but training jobs typically require powers of two, leaving 8 GPUs per rack as spares for failure recovery.            |
|   7 | Queue uses annotations like required, preferred, and unconstrained to define how strictly a job must adhere to topology constraints.                  |
|   8 | HPC verification pods must be configured to bypass Queue admission and be preemptible to avoid blocking customer workloads.                           |
|   9 | Node hot swap allows replacing a failed node within the same rack without restarting the entire job, preserving training progress.                    |
|  10 | Queue relies on node taints to detect hardware failures, as it does not directly interpret GPU error codes or test results.                           |
|  11 | Cluster fragmentation occurs over time as jobs finish, leaving scattered free capacity that cannot accommodate large, topology-sensitive jobs.        |
|  12 | Configurable preemption in Queue allows high-priority hero workloads to preempt lower-priority jobs to clear fragmented racks.                        |
|  13 | Quota borrowing and cohort hierarchies help manage capacity by allowing unused quota to be shared across different workload types.                    |
|  14 | Inference workloads can utilize spare rack capacity because they are preemptable and can fail over to other instances.                                |
|  15 | Scheduling is an NP-hard problem, so no perfect solution exists, but combining bin-packing algorithms with topology requirements optimizes placement. |

# Video

[![Video thumbnail](https://img.youtube.com/vi/_njXLk28JT0/hqdefault.jpg)](https://www.youtube.com/watch?v=_njXLk28JT0)

[Watch on YouTube](https://www.youtube.com/watch?v=_njXLk28JT0)
