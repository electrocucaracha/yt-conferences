---
layout: default
title: "Your Peers Are Struggling With LLM Inference on... Danielle Cook, Akamai & Andy Suderman, Fairwinds"
nav_order: 168
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Danielle Cook and Andy present data from a survey of 200 practitioners and CNCF sources to address the challenges of running AI inference on Kubernetes, identifying tooling and platform maturity as..."
resource: "https://www.youtube.com/watch?v=HMcnjNuwjAY"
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

Danielle Cook and Andy present data from a survey of 200 practitioners and CNCF sources to address the challenges of running AI inference on Kubernetes, identifying tooling and platform maturity as the primary barrier to adoption.
The session highlights that while Kubernetes is the de facto standard for AI workloads, organizations face significant complexity, with only 7% deploying inference stacks daily compared to traditional applications, and average GPU utilization remaining as low as 5%.
Key technical recommendations include right-sizing workloads to improve scheduling, scaling based on inference-specific metrics like time to first token rather than CPU usage, and implementing inference-aware gateways to optimize routing and cache efficiency.
The speakers also emphasize the critical "people problem," noting that 47% of respondents cite culture and unclear ownership as the biggest blockers, urging teams to define clear responsibilities for platform and application teams.
Finally, they provide a five-step action plan: start with a conforming cluster, reduce model startup times, auto-scale on inference signals, deploy intelligent routing, and establish SLOs for time to first token to ensure reliable performance.

# Main Points

|   # | Main point                                                                                                                                                                                          |
| --: | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | Akamai commissioned a survey of 200 practitioners running AI in production, finding that tooling and platform maturity are the top barriers to running inference close to users.                    |
|   2 | Kubernetes is the de facto default for running AI workloads, with 66% of organizations hosting generative AI using it, yet only 7% deploy these stacks daily due to complexity.                     |
|   3 | Performance expectations are high, with 82% of practitioners requiring end-to-end response times under 500 milliseconds and 64% requiring under 250 milliseconds.                                   |
|   4 | Most teams measure performance using P95 or P99 latencies rather than averages, and over 70% need the ability to roll back inference performance within an hour.                                    |
|   5 | Average GPU utilization across Kubernetes clusters is only 5%, exacerbating cost issues and highlighting the need for better scheduling and resource management.                                    |
|   6 | Practical scheduling improvements include using Dynamic Resource Allocation, managing shared GPU usage with queues, and right-sizing workloads to optimize accelerator utilization.                 |
|   7 | Scaling inference workloads requires moving beyond CPU-based metrics to use inference-specific signals such as queue depth, KV cache status, and time to first token.                               |
|   8 | Traditional load balancing is insufficient for LLMs because replicas maintain separate KV caches, making routing based on cache state and model load critical for efficiency.                       |
|   9 | A case study showed that implementing an inference-aware gateway doubled prefix cache hit rates from 35% to 70% and reduced time to first token by over 35% without new hardware.                   |
|  10 | Despite 60% of respondents stating that proximity to users is critical, architecture trends show stagnation, with multi-region adoption declining and centralized cloud regions remaining dominant. |
|  11 | The "people problem" remains a significant blocker, with 47% citing culture as the biggest obstacle, and many teams lacking clear ownership of inference infrastructure components.                 |
|  12 | Platform teams are increasingly expected to own inference infrastructure, requiring them to define clear responsibilities for SLOs, cost allocation, and secure developer enablement.               |
|  13 | Organizations should assess their maturity using frameworks like the CNCF Cloud Native Maturity Model, which now includes AI-specific topics for placement and scaling.                             |
|  14 | Recommended steps for improving inference on Kubernetes include starting with a conforming cluster, reducing model startup times, and auto-scaling based on inference signals.                      |
|  15 | Deploying an intelligent inference-aware gateway is essential for routing requests efficiently based on model state and cache availability.                                                         |
|  16 | Teams should set SLOs on time to first token, targeting P95 metrics, and plan rollback procedures accordingly to meet strict performance requirements.                                              |

# Video

[![Video thumbnail](https://img.youtube.com/vi/HMcnjNuwjAY/hqdefault.jpg)](https://www.youtube.com/watch?v=HMcnjNuwjAY)

[Watch on YouTube](https://www.youtube.com/watch?v=HMcnjNuwjAY)
