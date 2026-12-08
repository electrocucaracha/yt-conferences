---
layout: default
title: "Optimize Your Heterogeneous AI Cluster - Mengxuan Li, Dynamia.ai"
nav_order: 261
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: Hami is a Kubernetes scheduler plugin designed to optimize heterogeneous AI clusters by addressing low GPU utilization and inefficient resource allocation.
resource: "https://www.youtube.com/watch?v=fK2SRPUgi1s"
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

Hami is a Kubernetes scheduler plugin designed to optimize heterogeneous AI clusters by addressing low GPU utilization and inefficient resource allocation.
It provides two core capabilities: GPU slicing, which allows multiple workloads to share a single GPU through software-based isolation or flexible hardware partitioning (MIG), and topology-aware scheduling, which optimizes device selection based on interconnects like NVLink to maximize performance.
The project supports various accelerators, including NVIDIA, AMD, and AWS Neuron, and has been adopted by major enterprises to significantly improve cluster efficiency and reduce hardware costs.
Recent updates introduce a DRA-compatible version for better observability and scheduler agnosticism, as well as a remote GPU feature that enables users to access cluster GPUs from CPU-only nodes or laptops.
The future roadmap focuses on super-pod topology for multi-node scheduling, kernel-level isolation using CUDA native features like MPS, and enhanced security for multi-client remote access.

# Main Points

|   # | Main point                                                                                                                                         |
| --: | -------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | The speaker is the maintainer of the Hami project from Dynamic AI, presenting optimizations for heterogeneous AI clusters.                         |
|   2 | Traditional Kubernetes GPU allocation requires whole cards, leading to low utilization when workloads use minimal memory.                          |
|   3 | GPU topology affects performance; optimal allocation requires GPUs connected via NVLink or on the same NUMA node.                                  |
|   4 | Hami acts as a scheduler plugin providing GPU slicing and topology-aware scheduling to optimize resource usage.                                    |
|   5 | The project is compatible with Kubernetes, Volcano, Koordinator, and the K8s scheduler, supporting NVIDIA, AWS Neuron, and AMD accelerators.       |
|   6 | GPU sharing allows multiple workloads to share a single GPU, improving overall cluster utilization by approximately 1.5 times.                     |
|   7 | Hami uses a custom device plugin and HamiCall to enforce container-level memory limits and isolate workloads.                                      |
|   8 | Users can specify GPU memory limits in Kubernetes manifests, which are enforced transparently without code changes.                                |
|   9 | Production users include China Merchants Bank and Xie Xing Express, which reduced GPU scaling needs and improved utilization to over 90%.          |
|  10 | A new feature called Flexible MIG dynamically partitions NVIDIA A100 GPUs based on workload requirements without pre-configuration.                |
|  11 | The Remote GPU feature allows CPU-only nodes or laptops to access remote GPUs via TCP, enabling NVIDIA SMI commands and VM execution.              |
|  12 | Full AMD support was added in version 2.11, introducing software-based partitioning to complement hardware partitioning.                           |
|  13 | Hami DRA integrates with the Kubernetes Dynamic Resource Allocation framework to bridge traditional device plugin patterns.                        |
|  14 | Hami DRA automatically converts traditional resource requests into resource claims and manages their lifecycle.                                    |
|  15 | Observability features provide metrics for allocated GPU devices and memory, aiding in debugging pending pods.                                     |
|  16 | Hami DRA is scheduler-agnostic, allowing compatibility with Volcano, K8s, and other schedulers, though it lacks sophisticated topology scheduling. |
|  17 | The roadmap includes Super Pod topology to optimize network connections between nodes for large-scale workloads.                                   |
|  18 | Future versions will support kernel-level isolation using CUDA native approaches like cgroups and MPS.                                             |
|  19 | Remote CUDA capabilities will be enhanced to support multiple clients with resource limits and security isolation.                                 |
|  20 | The project aims to provide a comprehensive solution for GPU resource management in heterogeneous clusters.                                        |

# Video

[![Video thumbnail](https://img.youtube.com/vi/fK2SRPUgi1s/hqdefault.jpg)](https://www.youtube.com/watch?v=fK2SRPUgi1s)

[Watch on YouTube](https://www.youtube.com/watch?v=fK2SRPUgi1s)
