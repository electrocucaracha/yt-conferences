---
layout: default
title: "Fake It Until You Make It: Mocking... Eduardo Arango Gutierrez, NVIDIA & John Belamaric, Google"
nav_order: 95
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Eduardo Arango and John Bellamare present MOCA, an open-source library-level simulation tool designed to emulate NVIDIA GPU environments within Kubernetes clusters without requiring physical hardware."
resource: "https://www.youtube.com/watch?v=umTWiqnXtjg"
youtube_stats:
  view_count: 0
  like_count: 8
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

Eduardo Arango and John Bellamare present MOCA, an open-source library-level simulation tool designed to emulate NVIDIA GPU environments within Kubernetes clusters without requiring physical hardware.
By reverse-engineering the GPU discovery and injection process, MOCA simulates the `libnvidia-ml.so` library and integrates with the NVIDIA DRA driver and CDI specifications, allowing developers to run standard tools like `nvidia-smi` and test complex workloads on standard CPU nodes or local machines.
The solution supports dynamic configuration via YAML files to define heterogeneous clusters, including advanced features such as MIG support, IMEX fabric simulation for multi-node setups, and programmatic failure injection for chaos testing.
John Bellamare demonstrates how Google utilizes MOCA to simulate large-scale GB200 clusters for GKE scalability testing and Workload Aware Scheduling, proving that the unmodified upstream NVIDIA DRA driver recognizes the simulated GPUs as real.
The project, available under the Apache license, aims to democratize GPU access for CI/CD pipelines and is currently expanding its roadmap to include RDMA network simulation, Kata container support, and deeper integration with the Fake GPU Operator for horizontal scaling tests.

# Main Points

|   # | Main point                                                                                                                                                                        |
| --: | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | MOCA is a library-level simulation tool that allows developers to test GPU workloads on standard hardware like MacBooks without physical GPU access.                              |
|   2 | The project simulates the NVIDIA Management Library (NVML) to provide GPU inventory data, such as model, memory, and NUMA alignment, to the Kubernetes scheduler.                 |
|   3 | It uses CDI and NRI plugins to inject simulated library files into pods, enabling the Kubernetes orchestration layer to treat simulated nodes as having real GPUs.                |
|   4 | The tool supports simulating NVIDIA IMEX fabric features, allowing for the testing of multi-node GPU communication and compute domain workloads.                                  |
|   5 | Users can configure simulated clusters using YAML files to define custom GPU profiles, ranging from older models like T4s to upcoming generations like Rubin.                     |
|   6 | MOCA enables dynamic simulation features, including failure injection for chaos testing, such as simulating XID errors, ECC errors, and overheating conditions.                   |
|   7 | The project supports Multi-Instance GPU (MIG) simulation, allowing users to test MIG-specific processes and configurations in a CI environment.                                   |
|   8 | It integrates with the Fake GPU Operator project to facilitate horizontal scalability testing, enabling the simulation of thousands of nodes for scheduling and allocation tests. |
|   9 | The real NVIDIA SMI binary can run within simulated pods and correctly report the simulated GPU status and fabric topology.                                                       |
|  10 | Google uses MOCA for scalability testing of GKE and DRA functionality, including testing Workload Aware Scheduling across large simulated clusters.                               |
|  11 | The project is open source under the Apache license and is hosted in the NVIDIA K8s Infra repository, encouraging community contributions and issue reporting.                    |
|  12 | Future roadmap items include support for RDMA and network operator simulation, Kata containers, and KubeVirt integration.                                                         |
|  13 | The tool is designed to work with existing NVIDIA components like the Container Toolkit, Device Plugin, and DRA Driver without requiring modifications to the upstream software.  |
|  14 | Simulation stops at the pod level, meaning actual CUDA code execution will fail, but all API calls and orchestration logic are fully exercised.                                   |
|  15 | The team releases updates bi-weekly and is actively working on multi-rack network simulation to support broader testing scenarios.                                                |

# Video

[![Video thumbnail](https://img.youtube.com/vi/umTWiqnXtjg/hqdefault.jpg)](https://www.youtube.com/watch?v=umTWiqnXtjg)

[Watch on YouTube](https://www.youtube.com/watch?v=umTWiqnXtjg)
