---
layout: default
title: "k0s - CNCF Sandbox Distro Updates - Prithvi Raj, Mirantis"
nav_order: 312
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Prithvi Raj, a CNCF ambassador and community manager for K0s, introduces the project as a zero-friction Kubernetes distribution characterized by a single binary, no dependencies, and a distinct sep..."
resource: "https://www.youtube.com/watch?v=kD0sRAhlOcw"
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

Prithvi Raj, a CNCF ambassador and community manager for K0s, introduces the project as a zero-friction Kubernetes distribution characterized by a single binary, no dependencies, and a distinct separation between control plane and worker nodes.
This architecture allows for flexible deployment across diverse environments, such as running control planes on cloud instances while workers operate on edge devices like Raspberry Pis, with swappable components like container runtimes.
The talk highlights recent developments, including stable Windows support in versions 1.36 and 1.37, RISC-V support, and updates to the Helm chart and eBPF patching capabilities.
Additionally, Raj discusses Cosmotron, a sister project that acts as a hosted control plane and Cluster API provider for managing multi-tenant child clusters, noting that version 2.0 introduces new API versions, storage backends, and improved Windows worker node bootstrapping.
Looking ahead, the team is preparing for the K0s 1.38 release with IPv6 improvements and is currently undergoing the CNCF incubation process, inviting the community to participate in technical and non-technical contributions.

# Main Points

|   # | Main point                                                                                                                                                       |
| --: | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | K0s is a zero-friction Kubernetes distribution featuring a single binary with no dependencies.                                                                   |
|   2 | The project offers true separation between control plane and worker nodes, allowing flexible deployment across different environments like EC2 and Raspberry Pi. |
|   3 | K0s includes swappable components, such as the ability to run CRI-O instead of containerd.                                                                       |
|   4 | It is currently a CNCF sandbox project and can be easily deployed using a cURL command or Helm package.                                                          |
|   5 | Cosmotron is a sister project that acts as a hosted K0s control plane and cluster API provider for managing multi-tenant child clusters.                         |
|   6 | K0s follows a release cadence similar to upstream Kubernetes, with version 1.38 expected to follow Kubernetes 1.37.                                              |
|   7 | Windows support became stable in K0s versions 1.36 and 1.37.                                                                                                     |
|   8 | Recent updates include improvements to Helm charts, etcd, containerd, and NLLB patching for extending component patches.                                         |
|   9 | RISC-V support was introduced in version 1.36, with CI coverage available via Rise Runners, though no release artifacts exist yet.                               |
|  10 | Cosmotron version 2.0 introduced a new API version, new storage backends, and improved Windows operator internals.                                               |
|  11 | Cosmotron allows bootstrapping Windows worker nodes through CAPI providers for managed clusters on Linux or Windows.                                             |
|  12 | Updates to CAPI in-place upgrades and Windows worker nodes were made to align with K0s moving beyond beta status.                                                |
|  13 | The storage component is currently at V1 beta 2, representing a minor release improvement over V1 beta 1.                                                        |
|  14 | K0s CTL is a command-line tool similar to kubectl used for bootstrapping and managing K0s clusters via SSH.                                                      |
|  15 | K0s CTL enables the creation of multi-node clusters in a repeatable, templated way.                                                                              |
|  16 | Recent K0s CTL updates include bugfixes, new versioning, a rewritten SSH and remote host library, and controller config changes.                                 |
|  17 | Upcoming K0s 1.38 will feature improvements for IPv6 and version 2 aspects.                                                                                      |
|  18 | Future Cosmotron updates will include support for the ingress gateway API and CAPI chain upgrades.                                                               |
|  19 | The K0s incubation application to CNCF is in process, with technical and governance reviews starting soon.                                                       |
|  20 | New end users are being onboarded to participate as CNCF end user adopters.                                                                                      |
|  21 | Community members are encouraged to join the Slack channel, visit the K0s booth, and contribute technically or non-technically.                                  |

# Video

[![Video thumbnail](https://img.youtube.com/vi/kD0sRAhlOcw/hqdefault.jpg)](https://www.youtube.com/watch?v=kD0sRAhlOcw)

[Watch on YouTube](https://www.youtube.com/watch?v=kD0sRAhlOcw)
