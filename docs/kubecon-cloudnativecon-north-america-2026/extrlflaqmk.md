---
layout: default
title: "KubeVirt's Architectural Leap: Pluggability, AI... Vladik Romanovsky & Itamar Holder, Red Hat"
nav_order: 260
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Vlad Romanovsky and Itamar Holder, maintainers of the KubeVirt project, celebrated the project’s 10th anniversary by reflecting on its evolution from a controversial concept to a widely adopted clo..."
resource: "https://www.youtube.com/watch?v=EXtRLFlAqmk"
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

Vlad Romanovsky and Itamar Holder, maintainers of the KubeVirt project, celebrated the project’s 10th anniversary by reflecting on its evolution from a controversial concept to a widely adopted cloud-native virtualization solution.
They highlighted key architectural decisions, such as tying the virtual machine lifecycle to Kubernetes pods, which allowed KubeVirt to leverage native Kubernetes security models and components like CNI and CSI.
To manage the surge in feature requests and open pull requests, the team adopted a structured enhancement proposal process and developed an AI agent to track release progress and identify areas needing maintainer attention.
Recent technical advancements include support for confidential VMs, NVIDIA Grace Hopper and Blackwell architectures, and the integration of the Dynamic Resource Allocation (DRA) API for more granular resource control.
Finally, they introduced a new plugin framework designed to allow out-of-tree extensions without modifying core KubeVirt code, featuring three levels of complexity ranging from simple expressions to node-level hooks, alongside plans to support multiple hypervisors and integrate with agent sandboxing initiatives.

# Main Points

|   # | Main point                                                                                                                                                                                               |
| --: | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | KubeVirt celebrated its 10th anniversary and graduation, highlighting a decade of community growth and the resolution of early architectural uncertainties.                                              |
|   2 | The project adopted a cloud-native architecture that ties the virtual machine lifecycle to the Kubernetes pod lifecycle, running the virtualization stack inside a pod.                                  |
|   3 | This design allows KubeVirt to reuse core Kubernetes components such as CNI, CSI, device plugins, and the CPU manager, while leveraging the native security model.                                       |
|   4 | Early development required creating custom solutions like container disks and data volumes, which were later replaced by native Kubernetes features such as image volumes and volume populators.         |
|   5 | KubeVirt has achieved significant adoption, with projects like Tacton, Cluster API provider, and OSak building on top of it to provide VMs as a service or virtual nodes.                                |
|   6 | A new rendering API enables the creation of standalone Virt Launcher pod definitions, allowing KubeVirt VMs to run on edge devices using plain Podman or Docker Compose.                                 |
|   7 | To manage an explosion in feature requests and open pull requests, the project adopted a Kubernetes-style enhancement proposal process split into design, implementation, and stabilization phases.      |
|   8 | A release tracker and an AI agent were developed to monitor progress, estimate convergence likelihood, and identify areas requiring maintainer attention to ensure quality releases.                     |
|   9 | Work on confidential VMs is ongoing, with support for attestation reports on multiple architectures and an enhancement proposal to inject digests into VM registers for workload attestation.            |
|  10 | Support for NVIDIA Grace Hopper and Blackwell architectures was developed by forking KubeVirt, with privileged operations offloaded to a device plugin to keep the Virt Launcher unprivileged.           |
|  11 | DRA integration is a multi-year effort, with beta support for GPU and host devices, and ongoing work on networking and CPU drivers to provide more granular resource control.                            |
|  12 | A future claim manager aims to simplify resource allocation by allowing users to specify intent rather than complex resource claims, with vendors providing allocation policies.                         |
|  13 | A new plugin framework, defined in KEP 190, allows for out-of-tree extension of KubeVirt without modifying core code, inspired by Kubernetes evolution.                                                  |
|  14 | The plugin framework offers three levels of complexity: cell expressions for simple XML mutation, sidecar containers for structured API interactions, and node hooks for host-level operations via gRPC. |
|  15 | The KubeVirt plugins repository serves as an SDK to generate necessary deployment objects, RBAC, and container files, reducing boilerplate for plugin authors.                                           |
|  16 | Future plans include a marketplace for plugins, support for multiple hypervisors including Microsoft Hyper-V (MSHV), and integration with agent sandboxing for isolation.                                |
|  17 | KubeVirt is positioned as a strong isolation backend for AI agents due to its cloud-native nature, support for live migration, confidential computing, and complex hardware configurations.              |
|  18 | Additional KubeCon sessions and a booth are available for attendees to learn more about multi-hypervisor extension and contribute to the project.                                                        |

# Video

[![Video thumbnail](https://img.youtube.com/vi/EXtRLFlAqmk/hqdefault.jpg)](https://www.youtube.com/watch?v=EXtRLFlAqmk)

[Watch on YouTube](https://www.youtube.com/watch?v=EXtRLFlAqmk)
