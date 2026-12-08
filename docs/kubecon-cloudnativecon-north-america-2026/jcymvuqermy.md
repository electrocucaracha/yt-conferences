---
layout: default
title: "Metal3 Project Update! Whats New and Exciting? - Kashif Khan, Ericsson"
nav_order: 308
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Kashif Khan, a principal open source architect at Ericsson and maintainer of MetalCube, presents an overview of the project, which manages bare metal hosts through Kubernetes APIs to provision phys..."
resource: "https://www.youtube.com/watch?v=jCYMvuQErmY"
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

Kashif Khan, a principal open source architect at Ericsson and maintainer of MetalCube, presents an overview of the project, which manages bare metal hosts through Kubernetes APIs to provision physical servers as cluster nodes without requiring SSH or manual steps.
As a CNCF incubating project with over 100 contributors and production usage by major vendors like Red Hat and SUSE, MetalCube utilizes components such as the Bare Metal Operator and Ironic to handle physical operations, while integrating with Cluster API and IPAM for declarative lifecycle management.
Recent releases have focused on API stabilization, security enhancements including TLS and image digest pinning, and support for multi-arch PXE boot and OCI disk images.
Upcoming features aim to introduce top-of-rack switch management, multi-tenancy capabilities that allow teams to share hardware pools while keeping BMC credentials with infrastructure admins, and an imperative API for specific operational tasks.
Khan concludes by inviting the audience to attend upcoming talks on AI-driven security, multi-tenancy, and fuzzing, emphasizing the project’s active development and commitment to making bare metal management as declarative as the rest of the Kubernetes stack.

# Main Points

|   # | Main point                                                                                                                                                 |
| --: | ---------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | Metal Cube manages bare metal hosts through Kubernetes APIs by describing physical servers as resources to provision machines without SSH or manual steps. |
|   2 | The project has been a CNCF incubating project since last year and is currently aspiring for graduation.                                                   |
|   3 | The declarative model includes components such as the bare metal operator, Ironic for physical tasks, and a static IP address manager.                     |
|   4 | Cluster API provider Metal Cube extends the upstream Cluster API for declarative lifecycle management of the cluster.                                      |
|   5 | Ironic handles physical operations including power control, booting, writing OS images, and firmware upgrades.                                             |
|   6 | The project maintains a healthy community with over 100 contributors and more than 1000 GitHub stars across repositories.                                  |
|   7 | Metal Cube runs in production at Ericsson, Red Hat, SUSE, and Mirantis, with maintenance shared across vendors.                                            |
|   8 | Recent releases include the CAPM3 V1 beta 2 API on the V1.14 line, indicating API stabilization.                                                           |
|   9 | Ironic 39 is adapted through standalone operators, allowing bundled deployment without separate OpenStack Ironic installation.                             |
|  10 | Security enhancements include TLS, authentication, stricter URL validation, image digest pinning, and fast testing in CI.                                  |
|  11 | New provisioning features include OCI disk images, multi-arch PXE boot, and DHCP provisioning.                                                             |
|  12 | Upcoming features include top of rack switch management and network automation for automatic switch port and VLAN configuration.                           |
|  13 | Multi-tenancy allows teams to share one hardware pool while BMC credentials remain with infrastructure admins.                                             |
|  14 | The bare metal operator has introduced a V1 beta 1 API as a step towards a stable interface.                                                               |
|  15 | Additional in-motion features include pre-boot file injection and firmware inventory reporting on bare metal hosts.                                        |
|  16 | An API for imperative one-off operations is being developed for tasks outside the reconciliation loop.                                                     |
|  17 | Upcoming talks cover AI found on a zero day in Metal Cube, multi-tenancy, rack awareness, and declarative networking.                                      |
|  18 | Another session discusses fuzzing Metal Cube through control chaos.                                                                                        |
|  19 | A project kiosk is available all days in the morning section for further engagement.                                                                       |
|  20 | The roadmap focuses on making bare metal as declarative as the rest of the stack, with contributions welcome via site, GitHub, and Slack.                  |

# Video

[![Video thumbnail](https://img.youtube.com/vi/jCYMvuQErmY/hqdefault.jpg)](https://www.youtube.com/watch?v=jCYMvuQErmY)

[Watch on YouTube](https://www.youtube.com/watch?v=jCYMvuQErmY)
