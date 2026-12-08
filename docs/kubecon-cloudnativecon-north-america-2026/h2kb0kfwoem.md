---
layout: default
title: "Scaling Across the Horizon: Dynamic Hardware Composability for... Hidetsugu Sugiyama, Red Hat"
nav_order: 290
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Hideki Sugiyama, Chief Architect at Retbleed, introduces CORD (Composable Hardware in Disaggregated Infrastructure), a system designed to distribute LLM inference by enabling cloud-native composabi..."
resource: "https://www.youtube.com/watch?v=H2Kb0kfWOeM"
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

Hideki Sugiyama, Chief Architect at Retbleed, introduces CORD (Composable Hardware in Disaggregated Infrastructure), a system designed to distribute LLM inference by enabling cloud-native composability for disaggregated devices such as GPUs and CXL memory.
CORD addresses the resource imbalance and severe over-provisioning inherent in fixed hardware configurations by dynamically composing devices from resource pools, including GPU, J-BOG, and CXL memory, to support scale-out, scale-up, and scale-down operations.
The solution leverages an open system control plane over optical networks, such as NTT IOWN APN, to break distance barriers and facilitate high-speed, low-latency cross-site KV cache transfer between prefill and decode instances.
By dynamically providing CXL memory to decode sites, CORD reduces GPU over-provisioning, lowers costs and power consumption, and prevents out-of-memory crashes while maintaining high concurrency for large context windows.
The presentation concludes by highlighting the synergy between CORD and high-sparsity LLMs to optimize decoder nodes and invites the audience to further discussions on CXL memory development.

# Main Points

|   # | Main point                                                                                                                                                                            |
| --: | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | Hideki Sugiyama, chief architect at Retbleed and maintainer of CORD, presented how CORD facilitates the distribution of LLM inference.                                                |
|   2 | CORD stands for composable hardware in disaggregated infrastructure, enabling cloud-native composability for disaggregated devices like GPUs and CXL memory.                          |
|   3 | The system consists of three key components: a composable DRA driver and direct device scaler, and a composable resource operator.                                                    |
|   4 | CORD dynamically composes devices from resource pools, including GPU pools, J-BOG, and CXL memory pools, to ports running workloads such as bare metal.                               |
|   5 | Large-scale LLM inference currently suffers from resource imbalance and severe over-provisioning due to fixed hardware configurations.                                                |
|   6 | Phase two of the implementation introduces cloud-native composability by integrating J-BOG, GPU pools, and CXL memory pools on each CPU host.                                         |
|   7 | This integration allows the system to handle scale-out, scale-up, and scale-down power workloads effectively.                                                                         |
|   8 | Phase three breaks the distance barrier by leveraging an open system control plane over open APN or photonic networks, such as NTT IOWN APN.                                          |
|   9 | This approach achieves scale-across capability between multiple sites and enables advanced setups like preferred decode disaggregation over wide-area optical networks.               |
|  10 | Cross-site KV cache transfer in PD disaggregation preserves local GPU and RDMA NIC affinity while transferring data between the preferred instance site and the decode instance site. |
|  11 | Combining GPU direct RDMA with APN via a network gateway allows for seamless, high-speed, and low-latency KV cache transfer across distant sites.                                     |
|  12 | A major challenge in distributed LLM computing is GPU over-provisioning at the decode site, which CORD addresses by dynamically providing J-BOG.                                      |
|  13 | CORD expands memory capacity for high-sparse VLM decode and preferred staging tiers, increasing cache hit frequency and allowing the preferred process to be bypassed.                |
|  14 | This optimization enables the deployment of decode nodes with fewer GPUs and larger CXL memory, reducing both GPU costs and power consumption.                                        |
|  15 | Decoder nodes backed by CORD-orchestrated CXL memory pools maintain high concurrency across million-token contexts, eliminating out-of-memory crashes and preemption penalties.       |
|  16 | The main takeaways are breaking the distance barrier using CORD and ION APN, and resolving hardware resource imbalance using CORD.                                                    |
|  17 | The goal is to achieve synergy between CORD and high-sparse BLM to optimize decoder nodes.                                                                                            |
|  18 | Attendees are invited to a breakout session on Wednesday to discuss CXL memory development with CORD and to visit the ION booth for use case demonstrations.                          |

# Video

[![Video thumbnail](https://img.youtube.com/vi/H2Kb0kfWOeM/hqdefault.jpg)](https://www.youtube.com/watch?v=H2Kb0kfWOeM)

[Watch on YouTube](https://www.youtube.com/watch?v=H2Kb0kfWOeM)
