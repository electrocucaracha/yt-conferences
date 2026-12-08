---
layout: default
title: "AI-Aware Traffic Management: Scaling... Mofesola Babalola, Tempo.io & Hannah Olukoye, Consulting"
nav_order: 76
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: Hannah Olukoye and Mofesola present a session on scaling AI inference using Istio’s ambient mesh to resolve conflicts between rapid development and cost or security constraints.
resource: "https://www.youtube.com/watch?v=NulmF6shNxU"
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

Hannah Olukoye and Mofesola present a session on scaling AI inference using Istio’s ambient mesh to resolve conflicts between rapid development and cost or security constraints.
They highlight that traditional sidecar setups suffer from high memory usage and blind load balancing, whereas the ambient mode with Ztunnel caps memory at 7 megabytes per node and enables 100% compute reclamation.
Mofesola explains that effective AI traffic management requires state-aware routing to ensure subsequent requests are sent to the pod holding the cached context, significantly reducing latency compared to standard round-robin methods.
The speakers also detail a workflow for controlling GPU spend by allocating team budgets, measuring token metrics via JWTs at the edge, and executing staged rollouts with rollback capabilities.
Key takeaways include aligning infrastructure with budget constraints, reclaiming compute resources, routing natively to avoid proxy overhead, and leveraging session routing to cut median fast token time by 87% below saturation.

# Main Points

|   # | Main point                                                                                                                                         |
| --: | -------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | Hannah Olukoye and Mofesola presented on AI-aware traffic management and scaling inference using Istio ambient mesh.                               |
|   2 | Teams face conflicting priorities between product managers wanting faster shipping and platform teams focused on cost and security.                |
|   3 | Traditional Istio sidecar setups treat all token requests with equal priority, leading to blind load balancing issues.                             |
|   4 | Envoy sidecars consume approximately 135 megabytes of memory, which increases with higher request volumes.                                         |
|   5 | Istio ambient mode caps memory usage at 7 megabytes per node, significantly reducing resource overhead.                                            |
|   6 | Using Ztunnel in ambient mode allows for 100% reclamation of compute resources.                                                                    |
|   7 | Effective GPU scaling requires controlling spend by allocating specific budgets to each team.                                                      |
|   8 | Teams must measure tokens per metric to track usage and ensure accountability.                                                                     |
|   9 | Safe rollout strategies involve staged deployment starting at 5%, moving to 25%, and finally 100%, with rollback capabilities.                     |
|  10 | AI workloads require layer seven load balancing because native Kubernetes layer four methods cannot handle complex routing needs.                  |
|  11 | Load balancing for AI must consider which pod stores context, GPU availability, and KV cache status.                                               |
|  12 | An endpoint picker directs traffic to the specific backend pod that handled the previous request to maintain context.                              |
|  13 | Testing showed that using an endpoint picker with Istio significantly improves performance from the second turn compared to standard Istio.        |
|  14 | A bug was identified where Envoy sends the entire mesh address with mTLS, causing the endpoint picker to drop the port and default to round robin. |
|  15 | Mofesola submitted pull requests to the Envoy and Istio repositories to address the endpoint picker compatibility issue.                           |
|  16 | Istio with Envoy proxy at the edge enables tracking of team usage, token counts, and individual activity via JSON Web Tokens.                      |
|  17 | Key takeaways include aligning with budgets, reclaiming compute resources, and routing natively using inference pool bits.                         |
|  18 | Being state-aware through session routing can reduce median fast token time by 87% below saturation levels.                                        |
|  19 | Capacity planning is essential to handle the remaining traffic load after implementing state-aware routing.                                        |

# Video

[![Video thumbnail](https://img.youtube.com/vi/NulmF6shNxU/hqdefault.jpg)](https://www.youtube.com/watch?v=NulmF6shNxU)

[Watch on YouTube](https://www.youtube.com/watch?v=NulmF6shNxU)
