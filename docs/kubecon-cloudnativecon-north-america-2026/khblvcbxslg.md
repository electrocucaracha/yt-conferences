---
layout: default
title: "Many Clusters, One GPU Pool: Locality-Aware Scheduling and Data... Yiqing Wang & Adam Buran, Roblox"
nav_order: 65
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: Roblox engineers Yiqing and Adam present a blueprint for building a global AI training platform by pooling GPUs across five Kubernetes clusters in three AWS regions and their own data center using ...
resource: "https://www.youtube.com/watch?v=kHbLvCbxslg"
youtube_stats:
  view_count: 0
  like_count: 3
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

Roblox engineers Yiqing and Adam present a blueprint for building a global AI training platform by pooling GPUs across five Kubernetes clusters in three AWS regions and their own data center using MultiQueue and Dragonfly.
To address the limitations of their previous single-cluster setup, which suffered from idle GPUs and frequent job interruptions, they implemented MultiQueue to manage global quotas and priority tiers, allowing workloads to be dynamically scheduled across regions without user intervention.
This approach required building an external dispatcher to handle data locality and gang scheduling, ensuring that jobs are placed on clusters with the necessary hardware and network capabilities while minimizing cross-region data transfer costs.
To further optimize performance, they adopted Dragonfly, a CNCF-graduated P2P caching system, which reduced S3 read dependencies by 93% and accelerated model weight loading for LLM inference by up to nine times.
The resulting system achieved an 80% increase in useful training work per reserved GPU hour and an 80% reduction in job interruptions, demonstrating that a multi-cluster, cloud-agnostic architecture with robust data caching is essential for scalable and efficient AI infrastructure.

# Main Points

|   # | Main point                                                                                                                                                                    |
| --: | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | Roblox engineers Yiqing and Adam presented a blueprint for building a global GPU training platform using Multi Queue and Dragonfly.                                           |
|   2 | The team consolidated five Kubernetes clusters across three AWS regions and one on-prem data center into a single shared GPU pool.                                            |
|   3 | Previous single-cluster setups in US East 1 suffered from idle reserved GPUs, frequent job interruptions, and limited scalability.                                            |
|   4 | Multi Queue was selected over alternatives like Akamata and Unicorn because it natively supports priority tiers, preemption, and cross-cluster gang scheduling.               |
|   5 | Design principles include staying upstream with open-source releases, ensuring cluster isolation, maintaining cloud agnosticism, and failing open if custom components break. |
|   6 | The architecture uses a hub-and-spoke model where the hub manages global quota and user entry points, while spokes execute workloads locally.                                 |
|   7 | An external dispatcher controller ranks spokes based on hard checks like GPU type and networking, followed by data locality preferences.                                      |
|   8 | Data locality is prioritized for five minutes to ensure jobs run near their training data, but jobs can start in other regions to avoid long waits.                           |
|   9 | Three priority tiers (guaranteed, shared, opportunistic) allow teams to borrow idle GPUs while protecting guaranteed quotas through cross-cluster preemption.                 |
|  10 | On-prem hardware differences, such as SR-IOV RDMA and fixed rack capacity, are abstracted using Queue resource flavors to maintain a unified pool.                            |
|  11 | Metrics show an 80% increase in useful training work per reserved GPU hour and an 80% reduction in job interruptions compared to the old single-cluster setup.                |
|  12 | Dragonfly, a CNCF graduated P2P caching project, was adopted to reduce cross-region S3 transfer costs and improve data read speeds.                                           |
|  13 | Dragonfly splits files into pieces and serves them from local node caches, peer nodes, or seed peers before falling back to S3.                                               |
|  14 | Since April, Dragonfly has delivered over nine petabytes of data, with 93% of reads served from local or peer caches rather than S3.                                          |
|  15 | For LLM inference, Dragonfly accelerates model weight loading by up to nine times, reducing startup time from 23 minutes to under three minutes.                              |
|  16 | A data mobility controller named Fairy is being developed to pre-stage weights and checkpoints and move volumes across availability zones.                                    |
|  17 | Challenges include Multi Queue requiring identical hub and spoke specs, lack of global preemption views, and limited support for dynamic quota adjustments.                   |
|  18 | The team recommends establishing cloud-agnostic principles early to facilitate rapid scaling to new regions and providers.                                                    |
|  19 | Over half of Roblox's workloads now run outside the primary US East 1 region, demonstrating the effectiveness of the multi-cluster approach.                                  |
|  20 | The external dispatcher API allows for custom scheduling logic, such as cost optimization and prioritizing on-prem GPUs over cloud instances.                                 |
|  21 | Dragonfly cache keys are based on S3 URLs, with TTLs set to one week for GPU nodes and two weeks for peer nodes to manage eviction.                                           |
|  22 | Authorization is handled by ensuring only permitted namespaces can download data to the cache, with list and get actions falling back to S3 for security.                     |
|  23 | The team plans to open-source several supporting projects but is keeping core scheduling logic proprietary due to evolving business needs.                                    |

# Video

[![Video thumbnail](https://img.youtube.com/vi/kHbLvCbxslg/hqdefault.jpg)](https://www.youtube.com/watch?v=kHbLvCbxslg)

[Watch on YouTube](https://www.youtube.com/watch?v=kHbLvCbxslg)
