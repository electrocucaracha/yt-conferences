---
layout: default
title: "Time to Learn New Tricks to Improve... Alexander Kanevskiy, Intel & Sara Qasmi, T-systems"
nav_order: 150
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Alexander Kanevsky from Intel and Sarah Kasmi from T Systems presented a detailed analysis of web performance optimizations for Kubernetes using the Dynamic Resource Allocation (DRA) framework, spe..."
resource: "https://www.youtube.com/watch?v=UKfYT3IQBYc"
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

Alexander Kanevsky from Intel and Sarah Kasmi from T Systems presented a detailed analysis of web performance optimizations for Kubernetes using the Dynamic Resource Allocation (DRA) framework, specifically focusing on serving large language models.
Their experiments on two distinct hardware platforms, the RTX Pro 6000 and DGX B200, demonstrated that device placement significantly impacts key metrics such as time to first token, inter-token latency, and throughput.
The study revealed that standard NUMA alignment is often insufficient for modern CPU topologies; instead, precise alignment based on PCI routes or specific library configurations, such as adjusting NCCL peer-to-peer levels, is required to achieve optimal bandwidth, with misalignment causing up to a 62% drop in performance.
Kanevsky explained that modern CPUs have evolved from monolithic designs to tiled architectures, rendering traditional Linux NUMA views inaccurate and necessitating new DRA features like list attributes and derived attributes to correctly map hardware topology.
Furthermore, the presentation highlighted the importance of managing CPU-GPU interactions, where using NRI plugins to pin CPUs to the correct socket and adjusting core frequencies can reduce latency by up to 20%, while also noting that virtualization environments like QEMU may break peer-to-peer communication unless topology is explicitly exposed.
The speakers concluded that there is no single universal solution for performance optimization; users must measure their specific hardware paths, understand the underlying topology, and leverage new Kubernetes features to define precise constraints for device and native resource allocation.

# Main Points

|   # | Main point                                                                                                                  |
| --: | --------------------------------------------------------------------------------------------------------------------------- |
|   1 | Web performance optimizations on DRA depend heavily on hardware topology and device placement.                              |
|   2 | LLM serving performance is measured by time to first token, inter-token latency, and GPU throughput.                        |
|   3 | Data paths between CPU, GPU, host memory, and NICs are critical bottlenecks for AI workloads.                               |
|   4 | GPU-to-NIC alignment requires specific PCI root matching to achieve 100% bandwidth for KV cache transfer.                   |
|   5 | NUMA node alignment is not a universal solution; PCI root alignment is required on some platforms like DGX B200.            |
|   6 | On RTX Pro 6000 servers, NUMA alignment achieves full bandwidth, demonstrating that hardware-specific testing is essential. |
|   7 | GPU-to-GPU communication via NCCL requires correct device pairing and peer-to-peer level configuration.                     |
|   8 | Kubernetes default claims often select wrong device combinations, reducing bandwidth by up to 31%.                          |
|   9 | Adjusting NCCL peer-to-peer levels can increase GPU-to-GPU bandwidth by 40% on multi-GPU setups.                            |
|  10 | CPU-to-GPU latency is impacted by socket alignment; default Kubernetes pods often cross sockets.                            |
|  11 | Using NRI topology plugins to pin CPUs to the GPU socket reduces round-trip latency significantly.                          |
|  12 | CPU frequency scaling affects performance; enforcing higher boost frequencies improves token latency under load.            |
|  13 | Modern CPUs have split tiles for cores and I/O, making traditional NUMA numbers virtual and unreliable for topology.        |
|  14 | Linux kernel peer-to-peer detection algorithms do not account for internal CPU topology or IOMMU constraints.               |
|  15 | IOMMU enabled for VMs can force traffic to host memory, negating direct device-to-device communication.                     |
|  16 | DRA claims must use specific attributes like PCI root or list attributes to ensure correct device scheduling.               |
|  17 | List attributes allow defining multiple NUMA zones as equivalent for a single PCI root, improving scheduling flexibility.   |
|  18 | Derived attributes help standardize topology data across different DRA drivers for consistent comparison.                   |
|  19 | Virtualization environments like QEMU may expose devices incorrectly, preventing peer-to-peer communication.                |
|  20 | Node allocatable resources in DRA allow drivers to expose native resources like CPU and memory for constraint matching.     |
|  21 | NRI plugins enforce low-level container parameters such as CPU frequency and memory policies at runtime.                    |
|  22 | Multi-NUMA memory allocation with SNC mode improves bandwidth utilization for memory-bound workloads.                       |
|  23 | Performance optimization requires iterative measurement and understanding of specific hardware capabilities.                |
|  24 | There is no single silver bullet; users must measure and configure topology constraints per platform.                       |

# Video

[![Video thumbnail](https://img.youtube.com/vi/UKfYT3IQBYc/hqdefault.jpg)](https://www.youtube.com/watch?v=UKfYT3IQBYc)

[Watch on YouTube](https://www.youtube.com/watch?v=UKfYT3IQBYc)
