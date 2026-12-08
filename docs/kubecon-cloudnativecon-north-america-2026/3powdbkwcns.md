---
layout: default
title: "Multi-Cluster Orchestration System: Karmada Updates and Use Cases - Michas Szacillo, Bloomberg"
nav_order: 301
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Mihash Chilo, an engineering team lead at Bloomberg and a maintainer of the project, introduces Carmada (Kubernetes Armada) as a CNCF management system designed to simplify the administration of mu..."
resource: "https://www.youtube.com/watch?v=3poWDBkwCNs"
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

Mihash Chilo, an engineering team lead at Bloomberg and a maintainer of the project, introduces Carmada (Kubernetes Armada) as a CNCF management system designed to simplify the administration of multiple Kubernetes clusters across on-premises and cloud environments.
The platform streamlines multi-cluster operations by providing a unified endpoint for workload deployment, utilizing a scheduler that assigns workloads to the optimal cluster rather than individual nodes, and offering features such as cross-cluster failover to enhance platform resiliency.
Built with Kubernetes-native principles, Carmada integrates seamlessly with existing workflows and supports various Custom Resource Definitions (CRDs) to accommodate diverse user needs.
Chilo highlights the project’s rapid growth, noting over 700 contributors from 70 companies and more than 30 production adopters, including notable organizations like Huawei, Trip.com, and Bloomberg.
He proudly announces that Carmada officially graduated to a CNCF graduated project on September 3rd, following its progression from a sandbox project in 2021 to an incubating project in 2023, and invites the community to engage with the team at the upcoming conference.

# Main Points

|   # | Main point                                                                                                                                                        |
| --: | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | Mihash Chilo is an engineering team lead for the streaming analytics platform at Bloomberg and a maintainer of the Carmada project.                               |
|   2 | Managing multiple Kubernetes clusters becomes increasingly complex as organizations grow, creating a need for a unified management system.                        |
|   3 | Carmada, which stands for Kubernetes Armada, is a CNCF project that serves as a management system for on-premises and cloud-based Kubernetes clusters.            |
|   4 | The platform simplifies multi-cluster management by allowing administrators to add or remove clusters without requiring significant effort from end users.        |
|   5 | Users interact with a unified endpoint to deploy workloads, while Carmada handles the scheduling of those workloads to the appropriate clusters.                  |
|   6 | The Carmada API server is modeled after the Kubernetes API server to ensure simple integration with existing Kubectl workflows.                                   |
|   7 | The Carmada scheduler functions similarly to the Kubernetes scheduler but assigns workloads to clusters rather than pods to nodes based on scheduling candidates. |
|   8 | The system supports Kubernetes native resources and allows for easy extension to support various Custom Resource Definitions (CRDs).                              |
|   9 | Carmada includes cross-cluster failover capabilities that track cluster health and immediately shift applications to boost platform resiliency.                   |
|  10 | The project was published as open source in 2021, became a CNCF sandbox project that year, and graduated to incubating status in 2023.                            |
|  11 | Carmada officially became a graduated CNCF project on September 3rd, following a graduation application submitted in early 2025.                                  |
|  12 | The community includes over 700 individual contributors from 70 different companies, 13 maintainers, and more than 30 production adopters.                        |
|  13 | Public adopters of the platform include Huawei, Trip.com, Red Note, and Bloomberg.                                                                                |
|  14 | A subsequent talk by maintainer Joe will detail the managed Carmada platform running at Bloomberg.                                                                |
|  15 | An additional session later in the week will cover Carmada updates, use cases, and the project roadmap.                                                           |
|  16 | The Carmada team will be available at the Project Pavilion in Hall 5 at kiosk P3 B during the mornings of the conference week.                                    |

# Video

[![Video thumbnail](https://img.youtube.com/vi/3poWDBkwCNs/hqdefault.jpg)](https://www.youtube.com/watch?v=3poWDBkwCNs)

[Watch on YouTube](https://www.youtube.com/watch?v=3poWDBkwCNs)
