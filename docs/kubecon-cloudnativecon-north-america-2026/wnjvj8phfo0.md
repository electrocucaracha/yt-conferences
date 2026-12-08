---
layout: default
title: "Inside the Inference Load Balancer: Proxy/Controller Patterns for... Qianru Lao & Lu Zhang, OpenAI"
nav_order: 104
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "OpenAI’s inference team presents the evolution of their Inference Request Balancer (IRB), a system designed to optimize routing decisions for LLM inference requests across distributed GPU clusters."
resource: "https://www.youtube.com/watch?v=wNJVJ8PhFO0"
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

OpenAI’s inference team presents the evolution of their Inference Request Balancer (IRB), a system designed to optimize routing decisions for LLM inference requests across distributed GPU clusters.
The talk explains that early approaches using weighted consistent hashing and feedback loops struggled with cache affinity issues and load oscillations, particularly when engines had different hardware capabilities or cached states.
To address these challenges, the team adopted a control plane and data plane separation architecture, inspired by Kubernetes, where a global control plane computes optimized routing weights based on network latency, engine capacity, and latency profiles, while local data planes execute these decisions rapidly without synchronous round-trips.
This design significantly reduces network overhead by approximately 40% and allows for globally optimized traffic distribution that balances proximity with engine load and cache reuse.
Finally, the presentation details production protection mechanisms, including outlier penalties, bounded retries, and load shedding, which ensure system stability and graceful degradation under high stress or unexpected failures.

# Main Points

|   # | Main point                                                                                                                                                  |
| --: | ----------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | The Inference Load Balancer (IRB) selects GPU engines for inference requests to optimize latency, user experience, and GPU efficiency.                      |
|   2 | Engine selection considers load, error rates, network latency, and KV cache affinity to reuse cached context and reduce computation.                        |
|   3 | Early routing used weighted consistent hashing with a feedback loop to adjust weights based on performance signals like TTFT and TBOT.                      |
|   4 | This initial approach struggled with explainability, load imbalance across different GPU generations, and oscillations caused by cache disruption.          |
|   5 | The current architecture separates the control plane, which computes global routing weights, from the data plane, which makes fast local routing decisions. |
|   6 | This separation ensures no request waits on the control plane, as data planes use locally cached routing states for immediate decisions.                    |
|   7 | The control plane optimizer minimizes expected end-to-end latency by balancing network distance and engine-side load across the fleet.                      |
|   8 | Routing weights are published by the control plane and pulled by data planes, allowing globally optimized traffic distribution without synchronous delays.  |
|   9 | Production protection mechanisms include outlier penalties to reduce traffic to struggling engines and bounded retries to prevent overload cascades.        |
|  10 | Load shedding is used as a last resort to reject a controlled share of requests when capacity is insufficient, ensuring graceful degradation.               |
|  11 | The system handles spiky traffic by maintaining headroom in the destination pool and applying rate limits to absorb bursts.                                 |
|  12 | Routing decisions account for uncached tokens to reflect actual computational work, as aggregated user behavior smooths out individual request variations.  |
|  13 | Different model versions are treated as distinct models with separate backends, while GPU vendor differences are abstracted by the fleet team.              |

# Video

[![Video thumbnail](https://img.youtube.com/vi/wNJVJ8PhFO0/hqdefault.jpg)](https://www.youtube.com/watch?v=wNJVJ8PhFO0)

[Watch on YouTube](https://www.youtube.com/watch?v=wNJVJ8PhFO0)
