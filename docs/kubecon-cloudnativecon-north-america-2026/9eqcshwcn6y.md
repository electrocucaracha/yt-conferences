---
layout: default
title: "Beyond the Cluster Boundary: Sharing GPUs at Scale - Tim Killian, Snapchat"
nav_order: 186
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Tim Killian, a staff engineer at Snapchat, presents a solution for sharing constrained compute resources, specifically GPUs, across multiple Kubernetes clusters to overcome the inefficiencies of wa..."
resource: "https://www.youtube.com/watch?v=9EQCSHWCN6Y"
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

Tim Killian, a staff engineer at Snapchat, presents a solution for sharing constrained compute resources, specifically GPUs, across multiple Kubernetes clusters to overcome the inefficiencies of walled-off reservations.
The core challenge was enabling high-priority workloads to reclaim capacity from lower-priority batch jobs during off-peak hours without manual intervention, while maintaining a seamless operational model for existing teams.
To achieve this, Snap implemented a virtualization layer using Virtual Kubelet to create "virtual nodes" that bridge customer clusters with a centralized remote capacity pool, allowing pods to be scheduled as if they were local while actually running on remote infrastructure.
Access to these virtual nodes is strictly governed by the Queue admission controller, which manages granular workload-level quotas, borrowing logic, and preemption to ensure that entitled workloads can always reclaim resources.
This architecture successfully increased average GPU occupancy from under 50% to over 90%, saving tens of millions in annual costs, and provided a robust mechanism for handling cloud provider outages by centrally reallocating quotas rather than relying on ad-hoc manual paging.

# Main Points

|   # | Main point                                                                                                                                                                  |
| --: | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | Tim Killian, a staff engineer at Snapchat, presented a solution for sharing constrained compute resources like GPUs across multiple Kubernetes clusters.                    |
|   2 | The core problem is that Snap runs thousands of clusters and cannot consolidate all capacity into a single cluster due to scale and compliance limits.                      |
|   3 | Historically, teams held walled-off GPU reservations, leading to average occupancy under 50% because usage peaks and troughs did not align across teams.                    |
|   4 | The goal was to create a shared pool of idle GPUs while guaranteeing that reservation owners could reclaim capacity during peak demand.                                     |
|   5 | The solution involves separating service deployments from capacity placement using a virtualization layer and workload-level quotas.                                        |
|   6 | Virtual Kubelet is used to create virtual nodes in customer clusters that represent capacity in remote pool clusters, preserving the standard Kubernetes operational model. |
|   7 | When a pod is scheduled to a virtual node, dependencies like ConfigMaps and Secrets are copied to the remote cluster, and status is mirrored back.                          |
|   8 | The CNCF project Queue is used as an admission controller to gate access to virtual nodes based on quota and borrowing rules.                                               |
|   9 | Queue on the remote capacity pool cluster manages global quota, borrowing accounting, and preemption of lower-priority workloads to ensure high-priority jobs run.          |
|  10 | The system advertises quota to customers based on their entitlement plus any borrowable capacity, including resources that can be preempted from other borrowers.           |
|  11 | Multi-Queue was rejected for auto-scaled inference workloads because it breaks in-cluster metrics and exec capabilities required by Horizontal Pod Autoscalers.             |
|  12 | The platform achieved over 90% average occupancy in the biggest region, saving tens of millions of dollars in annual compute costs.                                         |
|  13 | Batch job wait times for high-priority workloads remained stable, while lower-priority jobs saw significant reductions in wait times.                                       |
|  14 | During a cloud provider outage that removed 20% of reservations, the platform allowed central quota adjustment to prioritize critical workloads without manual paging.      |
|  15 | The architecture supports cross-region failover by dynamically joining virtual nodes from other regions when local capacity is exhausted.                                   |
|  16 | Network connectivity relies on flat networks and a custom service mesh to ensure pod IPs are reachable across clusters without IP translation.                              |
|  17 | Virtual nodes are configured to represent homogeneous machine types and specific topologies to avoid scheduling surprises for customers.                                    |
|  18 | The platform is expanding to cover other constrained machine types beyond GPUs and supports cross-cloud provider connectivity if interconnects exist.                       |

# Video

[![Video thumbnail](https://img.youtube.com/vi/9EQCSHWCN6Y/hqdefault.jpg)](https://www.youtube.com/watch?v=9EQCSHWCN6Y)

[Watch on YouTube](https://www.youtube.com/watch?v=9EQCSHWCN6Y)
