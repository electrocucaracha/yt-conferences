---
layout: default
title: "Fighting Fire with Fire: Scaling KubeEdge... Yin Ding, Hongbing Zhang, Huan Wei & Yue Bao"
nav_order: 146
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Inding from VMware and Broadcom presented an overview of KubeEdge, a graduated CNCF project that bridges cloud and edge computing by enabling consistent application management across remote nodes w..."
resource: "https://www.youtube.com/watch?v=Eohw02WAp7g"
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

Inding from VMware and Broadcom presented an overview of KubeEdge, a graduated CNCF project that bridges cloud and edge computing by enabling consistent application management across remote nodes with unreliable connectivity.
The presentation highlighted KubeEdge’s capabilities for edge autonomy, low-resource device support, and its integration with AI through the Cedana framework for joint inference and federated learning.
A significant portion of the talk focused on the project’s vulnerability management challenges, noting that the volume of security reports has outpaced the capacity of its limited volunteer maintainers.
To address this, the team proposed an AI-driven workflow that automates scouting, prioritization, patch generation, and multi-agent verification to reduce manual triage time and improve resolution speed.
The session concluded with real-world use cases in retail, rail control, and logistics, along with an invitation for the community to contribute to the project’s open governance and security efforts.

# Main Points

|   # | Main point                                                                                                                                                                                |
| --: | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | KubeEdge is a CNCF graduated project that bridges cloud and edge computing to provide consistent application, resource, and data management across remote nodes.                          |
|   2 | The project addresses edge challenges such as unreliable internet connections, high latency, and the difficulty of distinguishing between dead nodes and temporary network outages.       |
|   3 | KubeEdge utilizes web sockets or MQTT for duplex connections and introduces new controllers like the edge controller and device controller to manage IoT workloads.                       |
|   4 | Edge autonomy is achieved through the edge core, an extension of Kubelet, allowing workloads to continue running autonomously when the connection to the control plane is lost.           |
|   5 | Users can deploy applications to edge nodes using standard Kubernetes commands, enabling features like rolling updates and rollbacks without manual over-the-air updates.                 |
|   6 | The platform supports low-resource devices with a minimum memory requirement of 128 megabytes and uses a pub/sub mechanism for device communication.                                      |
|   7 | KubeEdge is an open ecosystem with multiple Special Interest Groups, including AI, networking, node, and security, and is the first CNCF project to reach L3 supply chain security level. |
|   8 | The project integrates fuzzing and publishes third-party security audits, including a Kubernetes threat model and security protection analysis.                                           |
|   9 | The AI SIG, established in 2019, offers Cedana, a distributed AI collaboration kit supporting joint inference, federated learning, and incremental learning.                              |
|  10 | Joint inference allows edge nodes to run simpler models for low-latency responses, offloading complex analysis to the cloud when confidence scores are low.                               |
|  11 | Federated learning enables collaborative model training by aggregating parameters in the cloud while keeping raw data isolated on edge nodes to preserve privacy.                         |
|  12 | The security SIG was established three and a half years ago to manage vulnerabilities, but the volume of reports has accelerated due to AI-driven scanning.                               |
|  13 | The project faces resource constraints with only two to three engineers handling security, leading to slow resolution times and a backlog of pending reviews.                             |
|  14 | Many AI-generated vulnerability reports are false positives, wasting significant triage time that could be spent on actual fixes.                                                         |
|  15 | A proposed workflow uses AI agents to scout upstream Kubernetes fixes, prioritize vulnerabilities, and automatically filter out non-affected issues.                                      |
|  16 | The remediation pipeline aims to use AI to generate patches, which are then verified through CI/CD pipelines and multi-agent quality checks.                                              |
|  17 | A scoring system based on multiple AI agents will determine patch confidence, with low-confidence fixes requiring human review and high-confidence fixes proceeding to weekly meetings.   |
|  18 | Current implementation status includes 80% completion of scouting and multi-agent verification, with full automation of patch generation and verification as future goals.                |
|  19 | Real-world use cases include retail vending machines with customer analytics, railroad control systems, distributed robot simulation, and smart city applications.                        |
|  20 | The community features open governance with a Technical Oversight Committee and includes over 8,000 GitHub stars, 300 code contributors, and 2,000 community members.                     |
|  21 | Partners and adopters include industry leaders and universities, with regular meetings available for those interested in contributing to the AI or security SIGs.                         |

# Video

[![Video thumbnail](https://img.youtube.com/vi/Eohw02WAp7g/hqdefault.jpg)](https://www.youtube.com/watch?v=Eohw02WAp7g)

[Watch on YouTube](https://www.youtube.com/watch?v=Eohw02WAp7g)
