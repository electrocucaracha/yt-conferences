---
layout: default
title: "Hidden Pod Startup Latency: Container Image Pull - Omer Oz, LinkedIn"
nav_order: 369
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Amer Oz from LinkedIn presents a technical deep dive into optimizing container image pools to reduce pod startup latency, a critical bottleneck for large-scale Kubernetes fleets."
resource: "https://www.youtube.com/watch?v=DZgRiIrii40"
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

Amer Oz from LinkedIn presents a technical deep dive into optimizing container image pools to reduce pod startup latency, a critical bottleneck for large-scale Kubernetes fleets.
He explains that while network speeds have increased, the default sequential unpacking of container images and slow disk I/O remain primary causes of latency, particularly for large machine learning workloads.
By profiling the image pull path, Oz identified that the majority of time is spent on unpacking rather than downloading, leading to a solution focused on tuning concurrency settings and leveraging modern compression algorithms.
The team achieved a 3.6x improvement in P99 pod startup latency and 1.7x higher throughput per node by enabling parallel unpacking, adjusting Kubelet and containerd settings, and adopting the RAFS snapshotter to skip eager unpacking.
Additionally, they addressed download bottlenecks by removing internal serialization limits in containerd and utilizing local registries, demonstrating that simple infrastructure optimizations can significantly enhance fleet responsiveness and efficiency without complex workarounds.

# Main Points

|   # | Main point                                                                                                                                                              |
| --: | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | LinkedIn optimized container image pools to achieve 3.6x faster P99 pod startup latency and 1.7x higher throughput per node.                                            |
|   2 | Slow pod startups cause fleet rigidity, unreliable recovery from outages, and inefficient resource utilization due to over-provisioning.                                |
|   3 | Modern workloads, such as large-scale ML training, have demanding startup latency requirements that expose image pool bottlenecks.                                      |
|   4 | Industry workarounds like lazy loading and preloading add infrastructure complexity and shift costs to runtime network access.                                          |
|   5 | LinkedIn identified that image unpacking, not downloading, was the primary bottleneck, with sequential unpacking causing significant delays.                            |
|   6 | Tuning Kubelet and containerd concurrency settings enabled parallel image pulls and unpacking, increasing pool throughput by 71%.                                       |
|   7 | Reducing containerd download concurrency limited noisy neighbor behavior and prevented excessive load on container registries.                                          |
|   8 | Fleet-wide implementation reduced P99 image pull latency from 14 minutes to 4 minutes for Flink apps and from 7 minutes to 2 minutes for stateless apps.                |
|   9 | Storage amplification during image pulls means a 9 GB image can result in 20 GB of disk writes, making disk speed critical.                                             |
|  10 | Switching from Gzip to Zstd compression for container images provided a 1.8x speedup in unpacking time.                                                                 |
|  11 | Enabling parallel unpacking in containerd reduced pull duration from 48 seconds to 30 seconds for large images.                                                         |
|  12 | Adopting the RAFS snapshotter eliminated eager unpacking, reducing unpack duration to under 0.4 seconds and halving disk writes.                                        |
|  13 | RAFS decompresses files on access in kernel space, requiring only compressed image storage and minimal configuration changes.                                           |
|  14 | A serialization point in containerd limited total download throughput to 8 Gbps, which was removed to allow near-saturation of local disk speeds.                       |
|  15 | Local container registries and containerd instances significantly improved peak download speeds compared to cloud-based registries.                                     |
|  16 | P2P caching leverages aggregate cluster network throughput for large-scale artifact distribution, including model weights.                                              |
|  17 | Observability improvements included fixing overcounting in containerd pull throughput metrics and building granular Kubernetes event metrics.                           |
|  18 | Image layer size and count impact parallel unpacking efficiency, with larger layers dominating total pull time.                                                         |
|  19 | The solution prioritizes simplicity and reliability over complex workarounds, ensuring the application layer remains decoupled from artifact distribution complexities. |

# Video

[![Video thumbnail](https://img.youtube.com/vi/DZgRiIrii40/hqdefault.jpg)](https://www.youtube.com/watch?v=DZgRiIrii40)

[Watch on YouTube](https://www.youtube.com/watch?v=DZgRiIrii40)
