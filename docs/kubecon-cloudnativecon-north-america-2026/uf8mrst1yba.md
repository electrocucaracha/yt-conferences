---
layout: default
title: "Ground Control to Major Tom: We Need your Public... Andrew Block, Red Hat & Mike Wilson, Adobe"
nav_order: 190
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Adobe’s infrastructure teams, led by Mike Wilson and Andy Blanc, are migrating their private cloud environment from VMware to OpenShift Virtualization, a strategic shift driven by Broadcom’s acquis..."
resource: "https://www.youtube.com/watch?v=UF8mrSt1yBA"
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

Adobe’s infrastructure teams, led by Mike Wilson and Andy Blanc, are migrating their private cloud environment from VMware to OpenShift Virtualization, a strategic shift driven by Broadcom’s acquisition of VMware and a desire to align with modern cloud-native practices.
This initiative, branded as "Logos," leverages Kubernetes, KubeVirt, and GitOps tools like Argo CD to replace legacy click-ops workflows with declarative, version-controlled infrastructure management.
The transition required significant organizational changes, including the adoption of Architectural Decision Records (ADRs) to standardize decision-making across distributed teams and the integration of AI-assisted workflows for code review and manifest generation.
By collaborating closely with storage, networking, and platform teams, Adobe has successfully deployed development clusters and is preparing to scale to approximately 60 production clusters by 2027, aiming to provide a unified, Kubernetes-based interface that mirrors the flexibility of their public cloud "Ethos" platform.

# Main Points

|   # | Main point                                                                                                                                                                              |
| --: | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | Adobe is transitioning its private cloud infrastructure from VMware to OpenShift Virtualization due to a business decision following Broadcom's acquisition.                            |
|   2 | The migration aims to exit all Broadcom-acquired platforms by 2028, requiring the deployment of approximately 60 new clusters in 2027 and a similar number in 2028.                     |
|   3 | Adobe’s public cloud platform, Ethos, serves as a design inspiration for the new private cloud initiative, named Logos, which focuses on providing a managed control plane.             |
|   4 | The team adopted a GitOps mindset, moving from manual changes and wikis to versioned, declarative manifests stored in Git repositories.                                                 |
|   5 | Key technologies used in the new architecture include Kubernetes, KubeVirt for virtualization, Argo CD for GitOps, and Open Cluster Management for multi-cluster operations.            |
|   6 | Architectural Decision Records (ADRs) were implemented to document decision-making processes, ensuring transparency and providing a source of truth for distributed teams.              |
|   7 | The project structure was designed to be AI-native, allowing Large Language Models to assist with code reviews, manifest generation, and verifying alignment with architectural intent. |
|   8 | Collaboration between compute, storage, and networking teams was essential, leading to improved performance profiles and stronger partnerships through shared problem-solving.          |
|   9 | The team deployed 20 development clusters to validate architectures, with one currently in production to stress-test the storage environment.                                           |
|  10 | Future plans include building a cluster factory using Cluster API (CAPI) to automate the deployment of large-scale private cloud environments.                                          |
|  11 | The initiative enables Adobe to offer Kubernetes on Kubernetes, allowing teams to focus on workloads while the platform team manages the underlying control plane.                      |
|  12 | Lessons learned emphasize the importance of explicit handoffs, continuous testing, and building collaborative relationships across different infrastructure teams.                      |
|  13 | The transition provides an opportunity to revisit and modernize legacy architectures in storage, networking, and compute that had remained unchanged for decades.                       |
|  14 | Adobe is exploring the potential to host AI agents and inference workloads on the new private cloud platform as part of its future capabilities.                                        |

# Video

[![Video thumbnail](https://img.youtube.com/vi/UF8mrSt1yBA/hqdefault.jpg)](https://www.youtube.com/watch?v=UF8mrSt1yBA)

[Watch on YouTube](https://www.youtube.com/watch?v=UF8mrSt1yBA)
