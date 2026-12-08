---
layout: default
title: "Here be DRAgons: Bringing native... Daniel Borkmann, Isovalent at Cisco & Aaron Campbell, Cisco"
nav_order: 6
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "This presentation by Isovalent engineers Daniel and Aaron details how Cilium integrates the Kubernetes Dynamic Resource Allocation (DRA) feature to provide native zero-copy networking capabilities,..."
resource: "https://www.youtube.com/watch?v=0Jt75OfvFBw"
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

This presentation by Isovalent engineers Daniel and Aaron details how Cilium integrates the Kubernetes Dynamic Resource Allocation (DRA) feature to provide native zero-copy networking capabilities, addressing performance bottlenecks caused by hardware misalignment and traditional network namespace overhead.
The speakers explain that standard virtual Ethernet pairs force packets through per-CPU backlog queues, leading to significant latency and performance drops, particularly under load, whereas the Netkit device pair uses BPF programs to bypass these queues and achieve host-namespace parity.
To further optimize high-speed networking, Cilium introduces two DRA drivers: one for SR-IOV Virtual Functions, which offers hardware offloads like multicast replication but limits host visibility, and another for Netkit queue leasing, which carves out physical NIC receive queues for direct application binding.
The queue leasing mechanism, merged into Linux kernel 7.1, enables zero-copy TCP performance for workloads using io_uring or GPU memory mapping, allowing single-stream throughput to reach up to 200 Gbps while maintaining standard kernel stack policy enforcement and observability.
These features, set to release with Cilium 1.21, simplify operations by consolidating IPAM, BGP, and DNS management under a single CNI platform, eliminating the need for multiple CNIs and reducing operational complexity for high-performance AI and storage workloads.

# Main Points

|   # | Main point                                                                                                                                                         |
| --: | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
|   1 | DRA integration in Cilium enables native zero-copy networking for pods using Netkit and hardware offloads.                                                         |
|   2 | Kubernetes scheduling misalignment of GPUs and NICs can cause up to 60% performance drops due to lack of hardware topology awareness.                              |
|   3 | High-speed NICs offer features like SR-IOV, DPUs, and complex offloads that traditional Kubernetes abstractions do not fully leverage.                             |
|   4 | The Linux kernel memory provider concept allows NIC queues to be abstracted for zero-copy TCP workloads exceeding 100 Gbps.                                        |
|   5 | Traditional veth pairs traverse per-CPU backlog queues twice, causing latency issues and reliance on the ksoftirqd daemon under load.                              |
|   6 | Netkit devices eliminate network namespace overhead by using BPF redirect peer to switch namespaces directly, achieving host-level performance parity.             |
|   7 | Meta’s trial run showed Netkit reduced P99 latency from 12 seconds to 100 milliseconds under pressure compared to veth pairs.                                      |
|   8 | Cilium 1.21 will include native DRA support for networking, replacing multi-CNI setups and simplifying operations under a single platform.                         |
|   9 | The DRA workflow involves the Cilium agent discovering hardware, publishing resource slices, and binding resources to pods via CNI and NRI plugins.                |
|  10 | SR-IOV provides full hardware instances with dedicated queues and IR queues, suitable for multicast and high-performance trading but invisible to host policy.     |
|  11 | Queue leasing, merged in Linux 7.1, allows carving physical NIC queues out of the default RSS context to bind them to Netkit devices.                              |
|  12 | Queue leasing enables native zero-copy for io_uring and DevMem TCP, achieving up to 200 Gbps for single TCP flows without data copies.                             |
|  13 | Prerequisites for queue leasing include Linux 7.1+, Kubernetes 1.34+, Cilium Netkit data path mode, and NIC support for RSS, flow steering, and header-data split. |
|  14 | Configuration requires creating a Cilium network driver node config, a device class, and a DRA resource claim specifying the target pod IP and port.               |
|  15 | Flow steering rules are installed based on Layer 3 IP and Layer 4 port, directing specific traffic to leased queues while other traffic uses default RSS.          |
|  16 | The system automatically reconciles flow steering rules if pod IPs change and releases leased queues back to the pool upon pod termination.                        |
|  17 | Zero-copy packets still traverse the kernel network stack, allowing Cilium policy enforcement and observability while avoiding user-space copies.                  |
|  18 | Current limitations include lack of MAC or VLAN-based steering and no support for IPsec or PSP crypto offloads in the initial DRA implementation.                  |

# Video

[![Video thumbnail](https://img.youtube.com/vi/0Jt75OfvFBw/hqdefault.jpg)](https://www.youtube.com/watch?v=0Jt75OfvFBw)

[Watch on YouTube](https://www.youtube.com/watch?v=0Jt75OfvFBw)
