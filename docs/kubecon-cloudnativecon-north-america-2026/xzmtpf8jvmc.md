---
layout: default
title: "CoHDI: Bridging Kubernetes and Disaggregated Memory for Memory... Naoki Oguchi & Hidetsugu Sugiyama"
nav_order: 367
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Naoki from ESS Technologies and Hide Sugiyama from Red Hat introduce Kody, a CNCF sandbox project that bridges Kubernetes with composable disaggregated infrastructure to address memory constraints ..."
resource: "https://www.youtube.com/watch?v=XZmTpF8JVmc"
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

Naoki from ESS Technologies and Hide Sugiyama from Red Hat introduce Kody, a CNCF sandbox project that bridges Kubernetes with composable disaggregated infrastructure to address memory constraints in LLM inference.
The presentation highlights that traditional fixed hardware configurations lead to resource imbalance, where KV cache demand often exceeds GPU high-bandwidth memory (HBM) capacity, resulting in expensive over-provisioning or latency issues from storage eviction.
Kody solves this by enabling Kubernetes to dynamically compose CXL memory from a shared resource pool, allowing memory capacity to scale independently from GPU compute and follow workload demand.
This architecture supports multi-tier memory management, where CXL memory acts as an elastic capacity tier that is significantly faster than SSDs, thereby improving cache reuse and reducing the need for additional GPUs.
Furthermore, the speakers discuss advanced applications of Kody, including cross-site KV cache transfer over all-photonic networks and optimizing decoder nodes with large CXL memory pools to maintain high concurrency for long-context workloads while reducing power consumption and hardware costs.

# Main Points

|   # | Main point                                                                                                                                                                          |
| --: | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | Kody is a CNCF sandbox project that bridges Kubernetes and composable disaggregated infrastructure to enable memory-aware LLM inference.                                            |
|   2 | The project addresses the challenge of growing KV cache demand in agentic AI and long-context workloads that exceed GPU high-bandwidth memory capacity.                             |
|   3 | Traditional solutions like adding GPUs or using local DRAM are inefficient due to high costs or fixed capacity that does not scale independently from compute.                      |
|   4 | Composable infrastructure disaggregates servers into resource pools, allowing CXL memory to be dynamically attached to worker nodes based on specific workload requirements.        |
|   5 | Kody consists of three main components: the Composable Resource Operator, Composable DRA Driver, and Dynamic Device Scaler, along with modifications to Kubernetes.                 |
|   6 | The system operates in four phases: discovery of available resources, scheduling of pods, composition of hardware resources, and allocation of the attached CXL memory.             |
|   7 | LMCache utilizes the attached CXL memory as a second-tier cache, managing data movement between local DRAM and CXL memory based on utilization thresholds.                          |
|   8 | Initial evaluation results indicate that attached CXL memory is significantly faster than SSDs, with random reads being 10 times faster and writes 18 times faster.                 |
|   9 | Kody enables Kubernetes to dynamically compose hardware resources, including CXL memory, GPUs, and other PCI devices, to resolve resource imbalances and over-provisioning.         |
|  10 | The architecture supports scale-out, scale-up, and scale-down capabilities for AI workloads by integrating GPU and CXL memory pools via PCIe or CXL switches.                       |
|  11 | Future phases leverage OpenShift and all-photonic networks to achieve cross-site KV cache transfer, breaking distance barriers for distributed LLM inference.                       |
|  12 | GPU Direct RDMA combined with deterministic network gateways allows for high-speed, low-latency KV cache transfer between distant prefill and decode sites.                         |
|  13 | Dynamic CXL memory allocation to decoder nodes reduces GPU over-provisioning, allowing for fewer GPUs and lower power consumption while maintaining high concurrency.               |
|  14 | This approach enables the deployment of decoder nodes in smaller data centers without requiring massive power upgrades, preventing out-of-memory crashes in long-context scenarios. |
|  15 | Kody unlocks two key methods for extending KV cache beyond native GPU memory: high-sparsity LLM decode with CXL offload and a staging tier for peripheral instances.                |
|  16 | The core benefit is that fetching data from CXL memory is cheaper than recomputing it on the GPU, improving overall inference efficiency and cost-effectiveness.                    |
|  17 | The project aims to overcome fixed hardware resource imbalances and enable pure memory-bound workers that handle million-token contexts without preemption penalties.               |

# Video

[![Video thumbnail](https://img.youtube.com/vi/XZmTpF8JVmc/hqdefault.jpg)](https://www.youtube.com/watch?v=XZmTpF8JVmc)

[Watch on YouTube](https://www.youtube.com/watch?v=XZmTpF8JVmc)
