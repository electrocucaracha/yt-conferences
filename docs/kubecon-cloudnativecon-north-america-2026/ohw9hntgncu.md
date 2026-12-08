---
layout: default
title: "The Latest in GPU, TPU, NIC and Other Device... John Belamaric & Morten Jæger Torkildsen, Google"
nav_order: 263
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "The Device Management Working Group presented an update on the evolution of Kubernetes Dynamic Resource Allocation (DRA), highlighting its transition from a simple device plugin model to a sophisti..."
resource: "https://www.youtube.com/watch?v=ohw9hntgNCU"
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

The Device Management Working Group presented an update on the evolution of Kubernetes Dynamic Resource Allocation (DRA), highlighting its transition from a simple device plugin model to a sophisticated system capable of handling complex hardware like AI ASICs and CXL memory.
Key features shipped in Kubernetes 1.37 include extended resource requests for frictionless adoption, device taints for isolating faulty hardware without disrupting healthy nodes, and initial integrations with workload-aware scheduling.
Looking ahead to version 1.38, the group is focusing on more powerful resource APIs such as partitionable devices and consumable capacity, alongside smarter scheduling mechanisms like device binding conditions and preemption support.
A significant deep dive covered node allocatable resources, which allow DRA to manage CPUs, memory, and huge pages to optimize performance by aligning them with specific NICs and GPUs, while also addressing the complexity of integrating these resources with existing container specifications.
Finally, the session discussed the broader ecosystem impact, including integrations with projects like KubeVirt and Cluster Autoscaler, and outlined future work on in-place pod resizing and gang scheduling for complex multi-pod workloads.

# Main Points

|   # | Main point                                                                                                                                                                         |
| --: | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | The Device Management Working Group focuses on enabling effective configuration and allocation of accelerators and special devices in Kubernetes.                                  |
|   2 | Traditional device plugins used opaque integer counters, which are insufficient for modern hardware like AI ASICs, RDMA, and CXL memory.                                           |
|   3 | DRA went GA in Kubernetes 1.34 and has seen multiple feature graduations to GA in subsequent releases.                                                                             |
|   4 | DRA consists of four main parts: the Resource Slice API for device description, the Resource Claim API for requests, scheduler integration, and Kubelet API for device assignment. |
|   5 | The Resource Slice API allows vendors to describe granular device details such as product ID, architecture, memory, and core counts.                                               |
|   6 | The Resource Claim API enables users to specify exact device requirements or underspecify needs to allow flexible matching.                                                        |
|   7 | Kubernetes 1.37 introduced Extended Resource Requests, allowing cluster admins to adopt DRA while users continue using traditional device plugins.                                 |
|   8 | Device Taints graduated in 1.37, enabling individual device tainting to isolate failing hardware without disrupting workloads on healthy devices.                                  |
|   9 | Workload-aware scheduling integration in 1.37 allows attaching resource claims to pod groups rather than single pods.                                                              |
|  10 | Kubernetes 1.38 features include Partition Devices and Consumable Capacity to support advanced use cases like NVIDIA MIG and bandwidth sharing.                                    |
|  11 | Device Binding Conditions in 1.38 allow the scheduler to delay binding for fabric-attached devices until attachment is complete.                                                   |
|  12 | Preemption support is being added in 1.38 to allow higher-priority workloads to interrupt lower-priority ones using DRA.                                                           |
|  13 | Node Allocatable Resources with DRA, entering beta in 1.38, allows the scheduler to account for CPUs and memory allocated via both container specs and resource claims.            |
|  14 | This feature prevents double-counting resources and ensures proper CPU pinning and sharing for optimal performance.                                                                |
|  15 | Workload-aware scheduling enables gang scheduling of pod groups, such as leader-worker sets, to allocate shared resources atomically.                                              |
|  16 | Ecosystem projects like KubeVirt, Cluster Auto-scaler, and Carapace are integrating DRA support to manage complex device selections.                                               |
|  17 | Future work includes workload-aware preemption, representing complex hardware trees, and in-place mutability for attaching or detaching GPUs from running pods.                    |
|  18 | DRA is flexible enough to manage non-physical resources, such as locally cached models, through custom drivers.                                                                    |
|  19 | Fractional GPU scheduling is supported via time-sharing, MPS, and multi-instance GPUs, while fractional TPU support is not yet publicly available.                                 |
|  20 | Integration challenges for external components like Q and Cluster Auto-scaler involve understanding DRA's programmable scheduling and separate resource claim objects.             |
|  21 | The DRA plugin is part of the core Kubernetes scheduler, and most new features include scheduling components to interpret device and claim APIs.                                   |

# Video

[![Video thumbnail](https://img.youtube.com/vi/ohw9hntgNCU/hqdefault.jpg)](https://www.youtube.com/watch?v=ohw9hntgNCU)

[Watch on YouTube](https://www.youtube.com/watch?v=ohw9hntgNCU)
