---
layout: default
title: "Autonomous Orchestration for AI Infrastructure - Yodar Shafrir, ScaleOps"
nav_order: 374
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Yodar Shafrir, founder and CEO of ScaleOps, identifies four critical challenges in AI infrastructure: high compute and token costs, agentic reliability issues, and GPU availability problems."
resource: "https://www.youtube.com/watch?v=IfP_GX82xrE"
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

Yodar Shafrir, founder and CEO of ScaleOps, identifies four critical challenges in AI infrastructure: high compute and token costs, agentic reliability issues, and GPU availability problems.
He explains that AI agents are inherently wasteful and unreliable because they exhibit spiky, non-deterministic behavior, leading to significant resource allocation inefficiencies and an 80% higher failure rate compared to traditional microservices.
These failures often result in costly reruns of long-running steps and can trigger cascading outages across connected tools and microservices, making manual resource tuning impossible at scale.
To address these issues, ScaleOps provides a fully autonomous orchestration solution that dynamically allocates resources to every workload based on real-time context and historical behavior.
This approach ensures optimal cluster reliability, frees engineers from manual capacity planning, and reduces infrastructure costs by 70 to 80 percent.

# Main Points

|   # | Main point                                                                                                                                       |
| --: | ------------------------------------------------------------------------------------------------------------------------------------------------ |
|   1 | ScaleOps autonomously orchestrates cloud resources for production and AI infrastructure.                                                         |
|   2 | Four main problems in AI infrastructure include high compute cost, high token cost, agentic reliability issues, and GPU availability challenges. |
|   3 | Agents are extremely wasteful because they sit idle while waiting for work, requiring resource allocation for peak spikes.                       |
|   4 | Memory consumption remains high throughout the agent's lifecycle, contributing to significant resource waste.                                    |
|   5 | Agents fail 80% more often than traditional microservices due to non-deterministic and spiky behavior.                                           |
|   6 | Insufficient replicas and resources cause agents to crash, necessitating the rerun of entire steps and increasing token consumption.             |
|   7 | Agents communicate with many tools and microservices, which often lack sufficient resources to handle dynamic loads.                             |
|   8 | Microservice failures can lead to hallucinations, cascading outages, and reliability problems.                                                   |
|   9 | Agents operating outside the cluster, such as on customer laptops, connect to MCPs and face similar resource management issues.                  |
|  10 | Production clusters contain diverse agents, MCPs, and applications, making manual resource allocation impossible at scale.                       |
|  11 | ScaleOps provides a fully autonomous solution that orchestrates resources end-to-end with a single click.                                        |
|  12 | The solution considers history and behavior to ensure every workload receives exactly the resources it needs.                                    |
|  13 | ScaleOps ensures the best possible cluster reliability at any given time.                                                                        |
|  14 | Engineers are freed from capacity planning and manual resource tuning to focus on building and innovation.                                       |
|  15 | The solution cuts infrastructure costs by 70 to 80 percent.                                                                                      |

# Video

[![Video thumbnail](https://img.youtube.com/vi/IfP_GX82xrE/hqdefault.jpg)](https://www.youtube.com/watch?v=IfP_GX82xrE)

[Watch on YouTube](https://www.youtube.com/watch?v=IfP_GX82xrE)
