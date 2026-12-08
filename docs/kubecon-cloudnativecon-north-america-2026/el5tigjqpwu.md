---
layout: default
title: "Optimized Switchover Timing for Live Migration of Memory-Intensive Workloads - Aseef Imran, Red Hat"
nav_order: 40
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Asif, a software engineer at Red Hat, presents a novel algorithm to optimize the switchover timing in live VM migrations, addressing the common issue where pre-copy phases fail to converge due to h..."
resource: "https://www.youtube.com/watch?v=El5TiGjqpWU"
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

Asif, a software engineer at Red Hat, presents a novel algorithm to optimize the switchover timing in live VM migrations, addressing the common issue where pre-copy phases fail to converge due to high memory dirty rates.
He explains that while existing methods like timeouts and downtime ramps are often pessimistic or require complex, workload-specific tuning, his approach leverages the natural fluctuations in migration progress to identify optimal moments for switching to post-copy or stop-and-copy.
By defining a "stall" based on a configurable time window rather than individual iterations, the algorithm detects when a migration has stopped making meaningful progress and waits for a local minimum in remaining bytes to minimize downtime.
This method reduces the need for user-defined parameters to a single generic window size, making it more adaptable than traditional techniques.
Benchmarks on a Redis database workload demonstrated a fivefold improvement in downtime, reducing it from an average of 5,000 milliseconds to 1,000 milliseconds, although the effectiveness depends on the variability of the specific workload.

# Main Points

|   # | Main point                                                                                                                                                                               |
| --: | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | The presentation introduces a mechanism merged as alpha in KubeVirt 1.9 to optimize live migration, applicable to any migration orchestrator.                                            |
|   2 | Live migration uses pre-copy to iteratively transfer VM state, but may fail to converge if memory dirty rates are high, leading to excessive downtime.                                   |
|   3 | Post-copy migration allows the VM to run on the target while fetching missing memory pages from the source, minimizing pause time but increasing network latency.                        |
|   4 | Hybrid migration combines pre-copy and post-copy to reduce workload impact, but existing methods lack a reliable strategy for determining when to switch between phases.                 |
|   5 | Current approaches like timeouts are pessimistic and waste bandwidth, while downtime ramps require complex, workload-specific tuning and cannot trigger post-copy within certain ranges. |
|   6 | The proposed algorithm detects migration stalls by monitoring remaining bytes over a configurable time window rather than relying on iteration counts.                                   |
|   7 | A stall is defined when current remaining bytes exceed the minimum recorded outside the progress timeout window, indicating a lack of meaningful progress.                               |
|   8 | Upon detecting a stall, the algorithm identifies the historic minimum remaining bytes and triggers convergence actions like post-copy or stop-and-copy when that value reoccurs.         |
|   9 | This approach exploits workload phase shifts to switch over during local minima, optimizing downtime without requiring per-workload parameter tuning.                                    |
|  10 | The only user-configurable parameter is the progress timeout window size, which determines how long to wait for natural convergence before intervening.                                  |
|  11 | Benchmarks show a fivefold improvement in downtime for Redis workloads with high variation, though results depend on the specific workload's dirty rate behavior.                        |
|  12 | The algorithm was tested on VMs up to 1000 gigabytes and is designed for single migrations, with future plans to expose metrics for higher-level coordination of parallel migrations.    |

# Video

[![Video thumbnail](https://img.youtube.com/vi/El5TiGjqpWU/hqdefault.jpg)](https://www.youtube.com/watch?v=El5TiGjqpWU)

[Watch on YouTube](https://www.youtube.com/watch?v=El5TiGjqpWU)
