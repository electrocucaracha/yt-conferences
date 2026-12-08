---
layout: default
title: "In-Place Pod Resizing Like I'm 5: Scaling Without Restarts - Carlos Santana, AWS"
nav_order: 32
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Carlos Santana, a Senior Specialist Solutions Architect, presents a deep dive into the Kubernetes Pod Resizing API, which reached General Availability (GA) in version 1.35."
resource: "https://www.youtube.com/watch?v=b2eEL5AMmrk"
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

Carlos Santana, a Senior Specialist Solutions Architect, presents a deep dive into the Kubernetes Pod Resizing API, which reached General Availability (GA) in version 1.35.
This feature allows users to dynamically adjust CPU and memory limits for running pods without requiring a restart, addressing the traditional limitation where resource changes necessitated pod recreation and potential loss of state.
Santana explains that while memory resizing typically requires a restart due to application awareness of allocated memory, CPU resizing is non-disruptive because CPU is a time-sliced resource.
The talk details the technical journey from alpha to GA, highlighting the complex coordination required between the API server, kubelet, and cgroups, and demonstrates how tools like the Vertical Pod Autoscaler (VPA) can now leverage this API for in-place updates.
By enabling dynamic resource allocation, organizations can optimize node density, reduce costs, and improve the efficiency of workloads with spiky or variable resource demands, such as Java applications and batch jobs.

# Main Points

|   # | Main point                                                                                                                                                                                |
| --: | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | Pod resizing allows changing CPU and memory limits without restarting the pod, a feature that reached GA in Kubernetes 1.35.                                                              |
|   2 | The feature addresses the limitation of static declarative manifests by enabling dynamic resource adjustment for long-running applications.                                               |
|   3 | It requires coordination across multiple components, including cgroups, API validation, kubelet, and containerd, which delayed its GA status from 2019 to 2025.                           |
|   4 | Java applications are a primary use case, as they require high CPU during JVM startup but less CPU once warm, allowing for better node density.                                           |
|   5 | Resizing is configured per container in the pod spec, where users define the resize policy for CPU and memory.                                                                            |
|   6 | CPU resizing can be performed without a restart because CPU is time-sliced, whereas memory resizing typically requires a restart because memory is a hard limit.                          |
|   7 | The Kubernetes API server validates the resize request but does not decide when to resize; external controllers or users must trigger the action.                                         |
|   8 | The resize process involves a kubectl patch or HTTP request to the API server, which updates the pod spec, followed by the kubelet reconciling the desired state with the current status. |
|   9 | If a node lacks sufficient resources for the requested resize, the pod enters a deferred state, and the kubelet retries when resources become available.                                  |
|  10 | Cluster Autoscaler and Karpenter can detect deferred pods to provision new nodes or consolidate workloads based on the new resource requirements.                                         |
|  11 | Priority classes can be used to evict lower-priority "parking lot" pods to make room for higher-priority pods requesting more resources.                                                  |
|  12 | Vertical Pod Autoscaler (VPA) can be configured to use in-place resizing instead of pod recreation, supporting startup boost features for temporary CPU increases.                        |
|  13 | Memory shrinking is risky because applications may not be aware of reduced memory limits, making CPU resizing the more common and safer use case.                                         |
|  14 | Cgroup v2 is required for modern implementations and is available in EKS with Bottlerocket and Amazon Linux 23.                                                                           |
|  15 | Users should verify their Kubernetes version is 1.35 or higher to ensure the feature is GA and supported by their cloud provider.                                                         |

# Video

[![Video thumbnail](https://img.youtube.com/vi/b2eEL5AMmrk/hqdefault.jpg)](https://www.youtube.com/watch?v=b2eEL5AMmrk)

[Watch on YouTube](https://www.youtube.com/watch?v=b2eEL5AMmrk)
