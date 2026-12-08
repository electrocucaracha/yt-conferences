---
layout: default
title: "What’s New in Kairos, 2026 Edition - William Rizzo, Mirantis"
nav_order: 302
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "William Rizzo, a maintainer of Kairos, presents an update on the framework’s evolution, noting its current version 4.4.0 and the transition to a Monorepo structure that unifies build pipelines for ..."
resource: "https://www.youtube.com/watch?v=87RcH-ISgQY"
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

William Rizzo, a maintainer of Kairos, presents an update on the framework’s evolution, noting its current version 4.4.0 and the transition to a Monorepo structure that unifies build pipelines for distribution-agnostic Linux and Kubernetes infrastructure.
He highlights the progress of Hadron Linux, an immutable distribution built on musl and systemd, which now features eBPF-ready kernels, FIPS-compliant images, and CIS benchmarks, alongside the release of the Kairos Operator for Kubernetes-native day-two operations.
The presentation also covers the expansion of Provider Kubernetes to support K3s, K0s, and Kubeadm, as well as the release of Aurora Boot version 29, which introduces machine lifecycle management and serves as the backend for the CAPI fleet provider.
Additionally, Rizzo details the Kairos SCAPI provider, which enables the bootstrapping of worker nodes for hosted control planes like Kamaji, and directs the audience to further discussions on edge retail infrastructure and project pavilion sessions for more in-depth technical insights.

# Main Points

|   # | Main point                                                                                                                                              |
| --: | ------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | William Rizzo, a maintainer of Kairos, advises presenters to avoid using dark backgrounds for slides to ensure visibility on large screens.             |
|   2 | Kairos is defined as a framework for building and managing distribution-agnostic Linux and Kubernetes infrastructure in edge and cloud environments.    |
|   3 | The project has reached version 4.4.0 and transitioned to a Monorepo structure, allowing a single pipeline to build all Kairos binaries.                |
|   4 | Hadron Linux, an immutable minimal distribution built on musl and systemd, has reached version 0.5.3.                                                   |
|   5 | Hadron Linux features include eBPF-ready kernels, Aurora Boot 29 catalogs, and extensions focused on hardening trusted boot for UKI and non-UKI images. |
|   6 | FIPS-compliant images are available for the open-source ecosystem, and releases are gated on vulnerability scans.                                       |
|   7 | CIS images are currently available, with Kubernetes-side CIS images planned for future release.                                                         |
|   8 | The Kairos operator was released to manage day-two operations natively in Kubernetes, replacing the previous system upgrade controller.                 |
|   9 | The operator supports node draining, cordoning, upgrading, and rejoining clusters.                                                                      |
|  10 | Provider Kubernetes version 4.0 now supports K3s, K0s, and Kubeadm, indexing on the latest three minor Kubernetes releases.                             |
|  11 | Aurora Boot version 29 was released, introducing machine lifecycle management capabilities alongside previous BMC registration features.                |
|  12 | Aurora Boot allows users to register machines, preload images, change images, and upgrade systems.                                                      |
|  13 | The Kairos CAPI provider acts as a bootstrap and control plane provider for K0s, K3s, and Kubeadm worker nodes.                                         |
|  14 | This provider enables hosted control plane solutions like Kamaji to manage worker tenants in Kairos.                                                    |
|  15 | The CAPI fleet provider serves as an infrastructure provider for Kairos, consuming Aurora Boot to manage metal and virtual machine nodes.               |
|  16 | Additional details on edge retail work involving CAPI will be covered in a separate talk at Level 2, Room 255 A.                                        |
|  17 | Will Krum is available at the Project Pavilion on Tuesday from 10:30 to 2:30 to discuss the presented topics further.                                   |

# Video

[![Video thumbnail](https://img.youtube.com/vi/87RcH-ISgQY/hqdefault.jpg)](https://www.youtube.com/watch?v=87RcH-ISgQY)

[Watch on YouTube](https://www.youtube.com/watch?v=87RcH-ISgQY)
