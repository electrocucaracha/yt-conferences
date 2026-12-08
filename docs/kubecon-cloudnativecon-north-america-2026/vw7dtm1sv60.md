---
layout: default
title: "Fixing GPU Time-Slicing on Kubernetes: Dynamic, Memory-Safe Sharing for AI... Julien Semaan, Kubex"
nav_order: 350
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: 'This presentation by Julian from Cubex addresses the critical memory safety issues inherent in GPU time slicing on Kubernetes, where shared memory pools can lead to "noisy neighbor" problems that c...'
resource: "https://www.youtube.com/watch?v=Vw7DTM1SV60"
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

This presentation by Julian from Cubex addresses the critical memory safety issues inherent in GPU time slicing on Kubernetes, where shared memory pools can lead to "noisy neighbor" problems that cause out-of-memory errors for well-behaved workloads.
The speaker demonstrates that while time slicing offers flexibility and broad hardware compatibility compared to static MIG partitions, it lacks runtime enforcement, allowing a single misbehaving application to exhaust the shared VRAM and crash other pods.
To solve this, the talk introduces a combined solution using the Kai scheduler for precise fractional GPU accounting and placement, paired with the Hami core library to enforce strict per-container memory limits at the CUDA driver level.
By intercepting memory allocations, Hami ensures that a workload cannot exceed its configured budget, thereby containing the blast radius of memory leaks or spikes to the offending pod itself.
This approach effectively transforms time slicing from a risky sharing mechanism into a secure, memory-safe solution for AI inference workloads without requiring application-level changes.

# Main Points

|   # | Main point                                                                                                                                                                                            |
| --: | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | GPU time slicing on Kubernetes allows sharing compute and memory across pods but creates a noisy neighbor problem where one workload's memory leak can cause out-of-memory errors in other workloads. |
|   2 | Traditional time slicing tricks the Kubernetes scheduler into seeing more GPUs than physically exist, leading to shared memory pools without per-workload enforcement.                                |
|   3 | NVIDIA MPS adds a control daemon for memory allocation and fairness but introduces additional complexity and a single point of failure.                                                               |
|   4 | NVIDIA MIG provides hardware isolation for compute and memory but requires specific GPU support and static, predefined partition sizes that lack flexibility.                                         |
|   5 | The Kai scheduler, a CNCF sandbox project, handles GPU workload scheduling by using fractional accounting to determine how much of a GPU each pod requests.                                           |
|   6 | Kai uses a reservation pod to claim the physical GPU from Kubernetes while maintaining internal accounting for fractional workloads, improving placement over standard device plugins.                |
|   7 | Fractional requests in Kai guide scheduling decisions but do not enforce runtime memory limits, meaning noisy neighbors can still exhaust shared memory.                                              |
|   8 | Hamore, a CNCF incubating project, provides in-container memory enforcement through its Hamcore library, which sits between the CUDA runtime and driver.                                              |
|   9 | Hamcore intercepts CUDA API calls to enforce memory budgets without requiring application-level changes, rejecting allocations that exceed the configured limit.                                      |
|  10 | The combined solution uses Kai to calculate the memory limit based on the requested fraction and Hamore to enforce that limit at runtime.                                                             |
|  11 | In the demonstrated scenario, without enforcement, a misbehaving classifier caused an LLM to fail with a CUDA out-of-memory error despite being within its allocated fraction.                        |
|  12 | With Kai and Hamore integrated, the misbehaving classifier hit its own memory limit and restarted, while the other LLMs remained operational and responsive.                                          |
|  13 | This approach contains the blast radius of memory issues, ensuring one workload cannot consume the memory budget of its neighbors.                                                                    |
|  14 | Kai now supports MIG fractions with CUDA 13.4, and Dynamic Resource Allocation (DRA) is emerging as a future option for dynamic MIG partitioning.                                                     |
|  15 | Time slicing is more flexible and works on a wider range of GPUs compared to MIG, which offers better performance but requires static partitioning and specific hardware.                             |

# Video

[![Video thumbnail](https://img.youtube.com/vi/Vw7DTM1SV60/hqdefault.jpg)](https://www.youtube.com/watch?v=Vw7DTM1SV60)

[Watch on YouTube](https://www.youtube.com/watch?v=Vw7DTM1SV60)
