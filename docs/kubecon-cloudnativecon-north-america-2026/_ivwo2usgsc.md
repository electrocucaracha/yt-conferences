---
layout: default
title: "KubeRay 101 - Kai-Hsun Chen, Hark; Richard Liaw & Mengjin Yan & Jui-An Huang, Anyscale"
nav_order: 378
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "This presentation introduces KubeRay, a Kubernetes operator that manages the lifecycle of Ray clusters, and announces its recent donation to the CNCF Foundation."
resource: "https://www.youtube.com/watch?v=_iVwo2USgSc"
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

This presentation introduces KubeRay, a Kubernetes operator that manages the lifecycle of Ray clusters, and announces its recent donation to the CNCF Foundation.
The speakers explain that Ray is a framework for scaling AI and Python applications, while KubeRay provides specific Custom Resource Definitions (CRDs) such as RayCluster, RayJob, and RayService to handle long-lived development environments, ephemeral job execution, and high-availability online serving, respectively.
A case study from the startup Hark demonstrates how they utilize Ray and KubeRay to manage the entire AI model lifecycle, including data preparation with Ray Data, training with Megatron, and inference with Ray Serve, while integrating with multi-cloud schedulers like Multi-Queue.
The talk also highlights active community contributions from major tech companies like Google, Microsoft, and Red Hat, which have added features such as in-place upgrades, security compliance, and native Kubernetes workload API integration.
Finally, the session addresses technical challenges in multi-cluster environments, such as resource scaling overhead and lifecycle management, and clarifies the distinct operational layers of KubeRay compared to other orchestration tools like Growth.

# Main Points

|   # | Main point                                                                                                                                                             |
| --: | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | KubeRay has been donated to the CNCF Foundation, marking a significant milestone for the project.                                                                      |
|   2 | Ray is a framework for scaling AI and Python applications, providing a runtime to distribute workloads across clusters.                                                |
|   3 | Ray offers advanced libraries such as Ray Data, Ray Train, and Ray Serve to support various application needs.                                                         |
|   4 | The Ray project has over 44,000 stars on GitHub and was previously donated to the PyTorch Foundation.                                                                  |
|   5 | KubeRay acts as a Kubernetes operator that manages the lifecycle of Ray clusters and allocates resources automatically.                                                |
|   6 | KubeRay provides three Custom Resource Definitions: RayCluster for long-lived development, RayJob for ephemeral batch processing, and RayService for online serving.   |
|   7 | RayService supports high availability and zero-downtime upgrades for inference workloads.                                                                              |
|   8 | Hark, a startup working on computer use agents, uses Ray for its end-to-end model lifecycle, including data processing, training, and inference.                       |
|   9 | Hark utilizes Ray Data for heterogeneous data processing, combining CPU and GPU resources for tasks like resampling and text-to-speech.                                |
|  10 | The training workflow at Hark uses RayCluster with an Auto Scaler and integrates with Multi-Queue for resource management and quota admission.                         |
|  11 | Model serving at Hark employs RayService and Ray Serve LLM to ensure high availability and efficient deployment.                                                       |
|  12 | KubeRay integrates with third-party schedulers like Volcano, Unicorn, and Multi-Queue for gang scheduling capabilities.                                                |
|  13 | Microsoft contributed to the integration of the Kubernetes native workload API into KubeRay.                                                                           |
|  14 | AnyScale contributed the RayJob CR, while Google GKE contributed the RayService in-place upgrade feature.                                                              |
|  15 | Alibaba Cloud, AnyScale, and GKE are collaborating on a History Server component to preserve logs and events for better debuggability.                                 |
|  16 | Microsoft improved the ingress API integration, and Linkin contributed a RocksDB backend for Ray's Global Control Store.                                               |
|  17 | Google added Kubernetes RBAC integration for Ray token authentication and in-place pod resizing features.                                                              |
|  18 | Red Hat assisted with security compliance, including mTLS among Ray pods and network policy integration.                                                               |
|  19 | Multi-tenancy in KubeRay is typically managed using Kubernetes namespaces, with a recommendation to avoid sharing long-lived Ray clusters.                             |
|  20 | Reinforcement learning workloads on Ray involve creating actors for training, inference, and sandboxes, allowing complex loops to be written in simple Python scripts. |
|  21 | Challenges with Multi-Queue include performance overhead during reconnections and the complexity of managing lifecycle across multiple clusters.                       |
|  22 | The Multi-Queue community is responsive, with issues like re-queuing overhead being fixed rapidly to improve performance.                                              |
|  23 | Growth and KubeRay operate at different layers, with Growth handling orchestration directly on Kubernetes and KubeRay managing Ray cluster deployment.                 |
|  24 | Users are encouraged to join the KubeRay community, star the repository, and participate in the Ray Slack channel.                                                     |

# Video

[![Video thumbnail](https://img.youtube.com/vi/_iVwo2USgSc/hqdefault.jpg)](https://www.youtube.com/watch?v=_iVwo2USgSc)

[Watch on YouTube](https://www.youtube.com/watch?v=_iVwo2USgSc)
