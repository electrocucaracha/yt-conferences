---
layout: default
title: "The Scheduling Stack... Wojciech Tyczyński, Ricardo Rocha, Kaslin Fields, Decheng Dai & Jui-An Huang"
nav_order: 91
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "This KubeCon panel, moderated by Kaslin Fields, features scheduling experts from Anthropic, AnyScale, Google, and CERN discussing the evolution of Kubernetes scheduling for complex AI and HPC workl..."
resource: "https://www.youtube.com/watch?v=t-r-my2ngZ8"
youtube_stats:
  view_count: 0
  like_count: 1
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

This KubeCon panel, moderated by Kaslin Fields, features scheduling experts from Anthropic, AnyScale, Google, and CERN discussing the evolution of Kubernetes scheduling for complex AI and HPC workloads.
The discussion highlights a shift from treating individual pods as scheduling units to adopting workload-aware scheduling that understands higher-level application semantics, such as gang scheduling and topology constraints.
Panelists debate the balance between "tech islands" (custom, specialized schedulers) and upstream convergence, with Anthropic and AnyScale emphasizing the need for rapid iteration and flexibility in domain-specific environments, while Google advocates for a pluggable, framework-based approach to the core Kubernetes scheduler.
The conversation also addresses cluster boundaries, noting that while some organizations like CERN use multi-cluster federation to aggregate opportunistic resources due to hardware scarcity, others like Anthropic prefer massive single clusters to avoid the complexity and failure risks of splitting tightly coupled workloads.
Finally, the panel explores challenges in resource fragmentation and disruption handling, concluding that while no single solution exists, strategies like background defragmentation, priority-based preemption, and improved checkpointing mechanisms are critical for optimizing performance and cost in large-scale, multi-tenant environments.

# Main Points

|   # | Main point                                                                                                                                                                                                               |
| --: | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
|   1 | Kubernetes traditionally treated individual pods as scheduling units, which complicates the execution of complex distributed systems and AI workloads.                                                                   |
|   2 | The ecosystem demands a smarter control plane that natively understands higher-level application semantics to bridge the gap between the scheduler and frameworks.                                                       |
|   3 | Anthropic ran the default Kubernetes scheduler for three years but eventually built a custom solution because the default scheduler could not handle the complexity of machine learning workloads.                       |
|   4 | Maintaining a specialized "tech island" allows for faster iteration on specific needs, while still contributing improvements back to upstream Kubernetes.                                                                |
|   5 | Different workloads, such as pre-training, inference, and reinforcement learning, have distinct scheduling requirements that necessitate domain-specific schedulers.                                                     |
|   6 | Ray provides application-layer scheduling flexibility, allowing it to manage complex heterogeneous workloads and leverage Kubernetes capabilities effectively.                                                           |
|   7 | The scheduling stack should be viewed as a customizable framework rather than a binary, with a sane default implementation that can be extended for specific use cases.                                                  |
|   8 | Scheduling involves more than just placement; it includes queuing workloads over time, programming underlying infrastructure like GPU slices, and managing autoscaling.                                                  |
|   9 | CERN uses multi-cluster federation primarily to onboard opportunistic resources, such as GPUs from public clouds, HPC centers, and even underground experimental sites.                                                  |
|  10 | Anthropic operates a single large cluster of up to 65,000 nodes, finding that workloads generally fit within one cluster, making the bottleneck the distribution of teams and compliance rather than workload splitting. |
|  11 | Cluster size is less critical than workload characteristics; splitting a single coupled workload across multiple clusters increases the risk of failure.                                                                 |
|  12 | Fragmentation is a significant challenge for AI workloads requiring many chips, as data gravity and latency require workloads to run closely together.                                                                   |
|  13 | Anyscale addresses fragmentation by prioritizing training workloads with topological constraints and allowing lower-priority batch jobs to use idle resources, which can be preempted.                                   |
|  14 | Anthropic prevents fragmentation through custom scheduler rules and background jobs that scan for and resolve fragmented resources, though hardware and network failures remain more common issues.                      |
|  15 | CERN notes that machine learning workloads handle disruptions better than traditional scientific computing due to effective checkpointing, though generic checkpointing techniques are still being developed.            |
|  16 | Minor reconfigurations of the Kubernetes scheduler can yield significant performance improvements, such as 30% gains, which are crucial given the high cost of GPU resources.                                            |
|  17 | Handling vulnerabilities requires a cost-benefit analysis based on exposure, with some workloads requiring immediate upgrades while others can be managed due to isolation.                                              |
|  18 | The current Kubernetes architecture may not support the low-latency requirements of advanced frameworks, suggesting a need for better building blocks to integrate schedulers vertically.                                |
|  19 | Multi-layer scheduling remains necessary for organizations using diverse infrastructure, including Kubernetes clusters and on-prem bare metal machines, to provide higher-level orchestration.                           |

# Video

[![Video thumbnail](https://img.youtube.com/vi/t-r-my2ngZ8/hqdefault.jpg)](https://www.youtube.com/watch?v=t-r-my2ngZ8)

[Watch on YouTube](https://www.youtube.com/watch?v=t-r-my2ngZ8)
