---
layout: default
title: "Multi-Cluster Orchestration System: Karmada Updates and Use Cas... Joe Nathan Abellard & Hongcai Ren"
nav_order: 171
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Joe, a co-maintainer of Komada at Bloomberg, presented a project update highlighting the necessity of multi-cluster orchestration for ensuring high availability and disaster recovery in mission-cri..."
resource: "https://www.youtube.com/watch?v=ipBBiCJ0vd4"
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

Joe, a co-maintainer of Komada at Bloomberg, presented a project update highlighting the necessity of multi-cluster orchestration for ensuring high availability and disaster recovery in mission-critical environments.
He explained that Komada, a CNCF graduated project, functions as a Kubernetes management system that uses a standard Kube API server and a specialized scheduler to propagate workloads across multiple clusters based on policy-driven placement.
The talk detailed recent enhancements for AI workloads, including support for custom resources, priority-based scheduling, and overflow cluster affinities that optimize costs by exhausting on-premises resources before using cloud providers.
A case study from Bloomberg demonstrated how they built a highly available, managed multi-cluster platform atop Komada, addressing challenges in observability and scalability through custom operators, Thanos-based telemetry, and an operator-driven testing framework.
To improve performance under heavy load, Bloomberg developed a specialized "fan-out" scheduler for duplicated workloads, achieving significant reductions in end-to-end propagation latency, while the 2026 roadmap outlines upcoming features such as preemption, multi-cluster queuing, and asynchronous binding.

# Main Points

|   # | Main point                                                                                                                                                                         |
| --: | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | Multi-cluster orchestration is essential for disaster recovery, regulatory compliance, and maintaining service continuity across failure domains.                                  |
|   2 | Komata is an open-source Kubernetes management system that uses a standard Kube API server and a dedicated scheduler to manage workloads across multiple clusters.                 |
|   3 | The system employs a propagation pipeline involving resource detection, scheduling, binding, and execution to apply workloads to member clusters.                                  |
|   4 | New features for AI workloads include support for custom resources like Ray and Spark, priority-based scheduling, and federated resource quota enforcement.                        |
|   5 | Overflow cluster affinity allows users to exhaust on-premises resources before utilizing paid cloud providers, optimizing hybrid infrastructure costs.                             |
|   6 | Bloomberg built a managed multi-cluster platform on Komata to provide resilient, high-availability infrastructure for mission-critical workloads.                                  |
|   7 | The platform evolved from a standalone topology to a high-availability topology spanning multiple data centers to withstand the loss of an entire data center.                     |
|   8 | Observability challenges caused by telemetry fragmentation were solved using a Thanos-based stack with federation and sharding for unified metrics and alerting.                   |
|   9 | Scalability testing is automated using an operator-driven approach that provisions test environments and runs load tests with tools like Cluster Loader.                           |
|  10 | To reduce testing costs, Kubelet simulation via KRock is used to simulate the lifecycle of the majority of nodes in large-scale test clusters.                                     |
|  11 | A custom fan-out scheduler was developed for duplicated replica strategies to enable concurrent processing without maintaining complex state, significantly improving performance. |
|  12 | Performance benchmarks show the fan-out scheduler achieves under 1.5 seconds for P99 end-to-end propagation latency at 75 objects per second.                                      |
|  13 | Future roadmap items include preemption, multi-cluster queues for fair tenancy, Kubernetes DRA support, and federated rolling updates.                                             |
|  14 | Komata graduated to a CNCF project in September 2026, with contributors from nearly 300 organizations and production users including Bloomberg and Trip.com.                       |
|  15 | Member clusters do not need to run the same Kubernetes version, though using the most recent three minor versions is strongly recommended.                                         |
|  16 | Komata is not opinionated about cluster provisioning tools, allowing users to integrate existing infrastructure management processes like Terraform.                               |

# Video

[![Video thumbnail](https://img.youtube.com/vi/ipBBiCJ0vd4/hqdefault.jpg)](https://www.youtube.com/watch?v=ipBBiCJ0vd4)

[Watch on YouTube](https://www.youtube.com/watch?v=ipBBiCJ0vd4)
