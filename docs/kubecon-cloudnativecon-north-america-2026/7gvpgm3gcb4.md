---
layout: default
title: "Agentic Inference at Scale - Maroon Ayoub, Red Hat & Sean Horgan, Google"
nav_order: 19
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "This presentation by Red Hat and Google engineers details how LMD optimizes agentic inference in production by addressing the high input-to-output ratio characteristic of long-running AI sessions."
resource: "https://www.youtube.com/watch?v=7gvpGm3GCB4"
youtube_stats:
  view_count: 0
  like_count: 1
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

This presentation by Red Hat and Google engineers details how LMD optimizes agentic inference in production by addressing the high input-to-output ratio characteristic of long-running AI sessions.
By maximizing KV cache reuse and minimizing recomputation, LMD significantly reduces prefill compute costs, with production examples showing a drop from 16% to 4% prefill compute while doubling traffic.
The system achieves this efficiency through core capabilities such as KV cache-aware routing, prefill-decode disaggregation, and multi-tier offloading to CPU and storage, which collectively maintain context alive and prevent cache thrashing.
Beyond performance, LMD 1.0 introduces robust day-two operations, including zero-downtime rollouts and advanced flow control that prioritizes interactive users over batch workloads to ensure consistent service levels.
Looking ahead, the LMD Agentic Inference SIG aims to evolve from request-level to session-level orchestration, leveraging session state information and cross-layer coordination to unlock further scheduling efficiencies across the entire AI infrastructure stack.

# Main Points

|   # | Main point                                                                                                                          |
| --: | ----------------------------------------------------------------------------------------------------------------------------------- |
|   1 | Agentic workloads feature a massive input-to-output ratio, often reaching 100:1, making prefix cache reuse critical for efficiency. |
|   2 | Maximizing KV cache reuse and minimizing recompute unlocks hardware capacity and significantly reduces inference costs.             |
|   3 | Production data showed that fixing minor bugs in prompt handling reduced prefill compute from 16% to 4% while doubling traffic.     |
|   4 | LMD 1.0 packages core inference capabilities like KV cache-aware routing, PDD segregation, and offloading for agentic inference.    |
|   5 | The LMD router balances prefix cache affinity with load-aware routing to prevent hot spotting and maximize hit rates.               |
|   6 | Context is kept alive across CPU and storage tiers to prevent cache thrashing and avoid recomputing tokens during user pauses.      |
|   7 | PDD segregation specializes prefillers for compute and decoders for memory, isolating issues to maintain service level objectives.  |
|   8 | Day two operations in LMD 1.0 include zero-downtime rollouts, allowing configuration updates without user impact or downtime.       |
|   9 | Multi-tenancy flow control ensures non-interactive batch workloads do not degrade the experience for interactive users.             |
|  10 | The Agentic Inference SIG focuses on session-level orchestration rather than isolated request-level routing.                        |
|  11 | A layered architecture connects agentic clients, the LMD orchestration layer, and model engines via KV hints and events APIs.       |
|  12 | Session-native orchestration uses KV block indices and session state information to proactively plan cache retention and eviction.  |
|  13 | Flow control infrastructure holds and dispatches session traffic to optimize overall program completion and KV reuse.               |
|  14 | Policies like the "sounder agent" prevent idle GPU traps by pinning sessions during tool call pauses to avoid eviction.             |
|  15 | The ecosystem collaboration includes partners like NVIDIA Dynamo, vLLM, SGI Radix Arc, and Mooncake to advance agentic inference.   |

# Video

[![Video thumbnail](https://img.youtube.com/vi/7gvpGm3GCB4/hqdefault.jpg)](https://www.youtube.com/watch?v=7gvpGm3GCB4)

[Watch on YouTube](https://www.youtube.com/watch?v=7gvpGm3GCB4)
