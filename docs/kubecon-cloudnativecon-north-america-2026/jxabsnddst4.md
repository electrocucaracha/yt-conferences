---
layout: default
title: "DRA in KubeVirt Update - Alay Patel, Nvidia"
nav_order: 355
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "The presentation outlines the current status and future roadmap of Dynamic Resource Allocation (DRA) support in upstream KubeVirt, distinguishing between features available today, those in the upco..."
resource: "https://www.youtube.com/watch?v=JXAbSnddst4"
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

The presentation outlines the current status and future roadmap of Dynamic Resource Allocation (DRA) support in upstream KubeVirt, distinguishing between features available today, those in the upcoming 1.10 release, and future work.
Currently, KubeVirt 1.9 supports GPU pass-through via the NVIDIA DRA driver with an alpha feature gate, following significant milestones such as the initial alpha GPU DRA support in version 1.6 and architectural improvements in 1.8 to address VM migration challenges.
The upcoming release will introduce alpha-level support for CPU DRA and beta-level support for network DRA using binding plugins, while the Kubernetes ecosystem moves native DRA resources and NVIDIA GPU support toward beta status.
For CPU requests, the API remains consistent, but internally KubeVirt generates resource claims to request specific CPU amounts from the DRA driver, though NUMA alignment is not yet supported.
Future development focuses on enhancing user experience through "managed claims" to simplify PCI route and NUMA boundary alignment, alongside ongoing work on Multus network DRA support, with the community encouraged to participate in DRA support syncs for further feature discussions.

# Main Points

|   # | Main point                                                                                                                                                                                                    |
| --: | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | The presentation outlines the current status of Dynamic Resource Allocation (DRA) in upstream KubeVirt, distinguishing between features available today, those in the upcoming 1.10 release, and future work. |
|   2 | Green boxes indicate features available today, amber boxes indicate features arriving in release 1.10, and white boxes indicate future work.                                                                  |
|   3 | Significant effort was invested in aligning GPU and NIC support on the PCI route within upstream KubeVirt.                                                                                                    |
|   4 | In 2025, DRA reached General Availability (GA) in Kubernetes, prompting KubeVirt to begin experimenting with alpha GPU DRA support in version 1.6.                                                            |
|   5 | Challenges with VM migration led to a re-architecture of the implementation, resulting in a new alpha release in KubeVirt version 1.8.                                                                        |
|   6 | Kubernetes is working on releasing support for native DRA resources like CPU and memory, represented by KEP 5517.                                                                                             |
|   7 | NVIDIA released alpha support for pass-through GPUs via the DRA driver.                                                                                                                                       |
|   8 | As of KubeVirt 1.9, users can utilize GPUs backed by DRA with the NVIDIA driver, provided the alpha feature gate is enabled.                                                                                  |
|   9 | The upcoming release will include alpha-level support for CPUs with DRA and beta-level support for networks with DRA using binding plugins.                                                                   |
|  10 | In parallel, native DRA resources for CPU and memory are moving to beta in Kubernetes, and the NVIDIA DRA driver will ship GPU support.                                                                       |
|  11 | When CPUs are requested via DRA in KubeVirt, the API remains unchanged, but the system internally generates a resource claim for the CPU DRA driver if the feature gate is active.                            |
|  12 | Current CPU DRA support is generic and does not yet include NUMA alignment, which is a planned improvement.                                                                                                   |
|  13 | Future releases aim to improve the user experience for NUMA alignment by allowing users to specify a provisioner name that renders resource claims matching both PCI route and NUMA boundaries.               |
|  14 | This NUMA alignment improvement is tracked under the "managed claims" initiative, referenced as web 300.                                                                                                      |
|  15 | Multus network DRA support, previously demoed, is tracked by web 427 and is planned for merging in upcoming releases.                                                                                         |
|  16 | KubeVirt is actively developing DRA features for GPUs, networks, CPUs, and memory, with ongoing discussions focused on user experience improvements.                                                          |
|  17 | Users are encouraged to join the DRA support sync in KubeVirt to discuss feature requests or new use cases.                                                                                                   |
|  18 | Documentation and web scopes are available to help users get started with DRA in KubeVirt.                                                                                                                    |

# Video

[![Video thumbnail](https://img.youtube.com/vi/JXAbSnddst4/hqdefault.jpg)](https://www.youtube.com/watch?v=JXAbSnddst4)

[Watch on YouTube](https://www.youtube.com/watch?v=JXAbSnddst4)
