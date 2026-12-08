---
layout: default
title: "Groundhog Pod: Scaling AI Inference with Kata Pod Snapshots - David Justice & Roaa Sakr, Microsoft"
nav_order: 13
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: 'This presentation by Microsoft engineers David Justice and Roa Sakr introduces "Groundhog Pod," a solution that leverages Kata Containers and CUDA checkpoints to significantly reduce the startup la...'
resource: "https://www.youtube.com/watch?v=4FzdSErl41M"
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

This presentation by Microsoft engineers David Justice and Roa Sakr introduces "Groundhog Pod," a solution that leverages Kata Containers and CUDA checkpoints to significantly reduce the startup latency of AI inference pods.
By capturing the complete state of a lightweight virtual machine, including the guest kernel, CPU, memory, and GPU execution state, the technology allows for rapid restoration of workloads compared to traditional cold starts.
A live demonstration using a Pythia model on an NVIDIA Tesla T4 GPU showed a 65% improvement in startup time, reducing the time to serve the first request from 34 seconds to just 11 seconds.
The speakers explain that this reduction in latency minimizes the need for large buffers of idle pods during traffic spikes, thereby lowering infrastructure costs and improving resource efficiency.
Additionally, the technology supports other use cases such as ML training, where snapshots can preserve progress during failures or maintenance, and highlights future work on cross-GPU restoration, security for multi-tenant environments, and upstreaming these capabilities to the Kata Containers community.

# Main Points

|   # | Main point                                                                                                                   |
| --: | ---------------------------------------------------------------------------------------------------------------------------- |
|   1 | AI inference pods suffer from high startup latency, causing increased costs and request queuing.                             |
|   2 | Kata Containers runs workloads in lightweight VMs, allowing snapshots to capture CPU, memory, and kernel state.              |
|   3 | CRI-U checkpoints processes but does not capture kernel state, whereas Kata VM snapshots include the full guest environment. |
|   4 | Virtual CPU profiles define minimum feature sets to enable snapshot restoration across different CPU microarchitectures.     |
|   5 | CUDA checkpoints capture GPU execution state into guest RAM, consolidating workload state for easier replication.            |
|   6 | The snapshot process involves capturing GPU state via CUDA, then saving the entire VM state to storage.                      |
|   7 | Restoring from a snapshot involves starting the VM from the saved state and unlocking the GPU driver via CUDA.               |
|   8 | A demo showed a 65% improvement in startup time, reducing cold start from 34 seconds to 11 seconds on an NVIDIA Tesla T4.    |
|   9 | Lower startup latency reduces the need for large pod buffers, lowering costs during traffic spikes and quiet periods.        |
|  10 | Simulations indicate significant cost savings, such as $30 saved in a 3-minute-45-second window with H200 GPUs.              |
|  11 | Snapshots are also beneficial for ML training, allowing resumption from a checkpoint after failures or evictions.            |
|  12 | Future work includes restoring across different GPUs, optimizing restore speeds, and improving snapshot sizes.               |
|  13 | Security considerations include protecting snapshots in multi-tenant environments and supporting confidential containers.    |
|  14 | The team is upstreaming Kata snapshot and restore capabilities and integrating with Kubernetes and Containerd.               |
|  15 | Cross-architecture restoration, such as ARM to AMD64, is not supported, but same-architecture restores are feasible.         |
|  16 | GPU compatibility across different vendors remains a challenge, with current solutions focused on specific hardware skews.   |
|  17 | The team is exploring hypervisor-level GPU snapshotting as an alternative to CUDA checkpointing.                             |

# Video

[![Video thumbnail](https://img.youtube.com/vi/4FzdSErl41M/hqdefault.jpg)](https://www.youtube.com/watch?v=4FzdSErl41M)

[Watch on YouTube](https://www.youtube.com/watch?v=4FzdSErl41M)
