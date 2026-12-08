---
layout: default
title: "Saturated by Design - Maximizing Cluster... Dakota Sullivan & Isaac Wilson, The Trade Desk"
nav_order: 193
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Dakota and Isaac from The Trade Desk presented their strategies for maximizing resource utilization in on-premises Kubernetes clusters, which previously suffered from only 20% efficiency due to def..."
resource: "https://www.youtube.com/watch?v=U_R6VG9OQiE"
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

Dakota and Isaac from The Trade Desk presented their strategies for maximizing resource utilization in on-premises Kubernetes clusters, which previously suffered from only 20% efficiency due to default scheduling behaviors.
They addressed four key challenges: node scoring, deployment overscaling, fragmentation, and right-sizing.
By switching to "most allocated" scoring, they improved utilization to 85%, and they developed a custom scheduler plugin called Plimsoll to prevent temporary overscaling during rolling updates, further boosting efficiency to 90%.
To resolve fragmentation caused by topology spread constraints, they implemented a defragmentation plugin named Resource Shuffler, which respects Pod Disruption Budgets to move workloads and achieve 97% utilization.
Finally, they introduced Bento, a controller that uses an elastic, flexbox-like scaling model and real-time simulation to dynamically right-size workloads against fixed cluster capacity, allowing the system to handle rack failures and capacity changes without exceeding limits, ultimately achieving consistent 97% allocation and zero overscaling.

# Main Points

|   # | Main point                                                                                                                                             |
| --: | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
|   1 | The Trade Desk operates approximately 10 on-prem data centers with Kubernetes clusters averaging 1,500 to 3,000 nodes each.                            |
|   2 | On-prem infrastructure was chosen for cost efficiency, hardware customization, and to avoid paying competitors for hosting services.                   |
|   3 | Default Kubernetes scheduling settings resulted in only 20% cluster utilization due to node scoring and fragmentation issues.                          |
|   4 | Switching the scheduler scoring strategy from "least allocated" to "most allocated" increased utilization to 85% by packing nodes more efficiently.    |
|   5 | Deployment and ReplicaSet controllers created extra pods during rollouts and deletions, causing temporary overscaling despite max surge settings.      |
|   6 | A custom scheduler plugin named Plimsoll was developed to block overscaled pods from scheduling until terminating pods were fully removed.             |
|   7 | Plimsoll reduced overscaling to 0% and improved utilization to 90% by preventing unnecessary pod creation on fixed-capacity clusters.                  |
|   8 | Fragmentation caused by topology spread constraints and scheduling order left pockets of unusable capacity in the cluster.                             |
|   9 | A scheduler plugin called Resource Shuffler was created to move workloads and resolve fragmentation while respecting Pod Disruption Budgets.           |
|  10 | Resource Shuffler increased cluster utilization to 97% by dynamically reshuffling workloads to fit constrained pods.                                   |
|  11 | Right-sizing workloads in a fixed-capacity environment is difficult due to changing cluster capacity and conflicting workload owner requirements.      |
|  12 | A controller named Bento was built to model workloads elastically using a flexbox-like approach with basis, min, and max scale values.                 |
|  13 | Bento uses a simulation loop with the real Kubernetes scheduler to calculate ideal workload scales and converge on a stable cluster state.             |
|  14 | The simulation system is integrated into CI/CD pipelines to validate that workload changes will fit within cluster capacity before deployment.         |
|  15 | The combined solution achieves consistent 97% utilization with 0% overscaling, allowing the cluster to handle rack failures without spare capacity.    |
|  16 | The tools are not currently open source, but the team is seeking support to open-source Plimsoll, Resource Shuffler, and Bento.                        |
|  17 | The system is not deterministic due to inherent randomness in Kubernetes scheduling, requiring a Monte Carlo approach for accuracy.                    |
|  18 | The elastic scaling model supports future hybrid cloud strategies by allowing workloads to scale out to cloud providers when on-prem capacity is full. |

# Video

[![Video thumbnail](https://img.youtube.com/vi/U_R6VG9OQiE/hqdefault.jpg)](https://www.youtube.com/watch?v=U_R6VG9OQiE)

[Watch on YouTube](https://www.youtube.com/watch?v=U_R6VG9OQiE)
