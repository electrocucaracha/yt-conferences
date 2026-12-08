---
layout: default
title: "When GPUs Become NUMA Nodes: Challenges Running Kubernetes... Kevin Klues & Balbir Singh, NVIDIA"
nav_order: 152
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "This presentation addresses the challenges of running Kubernetes on memory-coherent hardware, such as NVIDIA GB200 systems, where GPUs are exposed as NUMA nodes."
resource: "https://www.youtube.com/watch?v=s8iVl8zx8dk"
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

This presentation addresses the challenges of running Kubernetes on memory-coherent hardware, such as NVIDIA GB200 systems, where GPUs are exposed as NUMA nodes.
In this mode, standard `malloc` calls can access GPU memory, which bypasses Kubernetes' cgroup accounting and breaks pod memory limits, leading to issues like memory overreporting, unintended OOM kills, and a lack of isolation between pods.
The speaker outlines failed attempts to patch these issues within Kubernetes using reserved memory APIs and NRI plugins, which proved fragile and insufficient.
Consequently, the solution involved introducing Coherent Driver-based Memory Management (CDMM) in the NVIDIA driver, which restores traditional memory separation while retaining CPU-GPU cache coherence.
Although CDMM resolves most issues, it required a minor Kubernetes patch to prevent the topology manager from stalling due to empty NUMA nodes, and CDMM is now the default mode for new drivers to ensure stable operation on these advanced platforms.

# Main Points

|   # | Main point                                                                                                                                 |
| --: | ------------------------------------------------------------------------------------------------------------------------------------------ |
|   1 | The presentation addresses challenges running Kubernetes with memory coherent hardware where GPUs act as NUMA nodes.                       |
|   2 | Traditional systems separate system DRAM managed by Kubelet from GPU memory managed by the NVIDIA driver via CUDA malloc.                  |
|   3 | Memory coherent platforms like GB200 connect CPU and GPU via NVLink, allowing direct pointer access without explicit memory copies.        |
|   4 | In NUMA mode, GPU memory is exposed as standard NUMA nodes, creating a unified memory pool visible to the OS.                              |
|   5 | This unification causes three main issues in Kubernetes: memory overreporting, broken pod API contracts, and lack of GPU memory isolation. |
|   6 | Memory overreporting occurs because CUDA malloc allocations are invisible to Kubelet, leading to incorrect scheduling decisions.           |
|   7 | Pod API contracts break because standard mallocs can pull from GPU memory, counting against pod limits and potentially causing OOM kills.  |
|   8 | GPU memory isolation fails because any container can malloc from any GPU memory, even if not assigned a specific GPU.                      |
|   9 | Initial attempts to hide GPU NUMA nodes from Kubelet using reserved memory APIs proved fragile and incompatible with dynamic MIG devices.  |
|  10 | Using an NRI plugin to restrict NUMA nodes per container addressed isolation but failed to fix memory limit accounting issues.             |
|  11 | Coherent Driver Based Memory Management (CDMM) was introduced as a driver-level solution to restore standard memory management.            |
|  12 | CDMM avoids onlining GPU memory as NUMA nodes, ensuring malloc and CUDA malloc operate on separate memory pools.                           |
|  13 | CDMM retains the key benefit of cache coherency between CPU and GPU, eliminating the need for explicit memory copies.                      |
|  14 | A residual issue with CDMM is that empty NUMA nodes remain in the system, causing Kubelet lockups when the topology manager is enabled.    |
|  15 | A Kubernetes patch was merged to skip zero-memory NUMA nodes during topology manager calculations, resolving the lockup.                   |
|  16 | CDMM became the default mode in the R615 driver, though NUMA mode remains available for specific use cases.                                |
|  17 | The DGX Spark platform requires a long-term Kubernetes fix to properly distinguish between CPU and GPU memory in NUMA mode.                |
|  18 | The transition to CDMM was driven by the need to support GB200 systems in Kubernetes without breaking existing memory accounting.          |

# Video

[![Video thumbnail](https://img.youtube.com/vi/s8iVl8zx8dk/hqdefault.jpg)](https://www.youtube.com/watch?v=s8iVl8zx8dk)

[Watch on YouTube](https://www.youtube.com/watch?v=s8iVl8zx8dk)
