---
layout: default
title: "Cache Me If You Can: LLM Inference with llm-d (with fun drawings) - Alexa Griffith, Red Hat"
nav_order: 59
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Alexa Griffith, a Senior Principal Software Engineer at Red Hat, presents a detailed overview of LMD, a tool designed to optimize large language model inference by addressing challenges such as GPU..."
resource: "https://www.youtube.com/watch?v=ixmKvIejJv4"
youtube_stats:
  view_count: 0
  like_count: 6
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

Alexa Griffith, a Senior Principal Software Engineer at Red Hat, presents a detailed overview of LMD, a tool designed to optimize large language model inference by addressing challenges such as GPU memory constraints, latency, and complex traffic patterns.
The presentation explains how LMD integrates into the Kubernetes ecosystem using resources like the Endpoint Picker, Inference Pool, and Gateway API to make intelligent routing decisions.
Key features discussed include prefix-aware routing to leverage KV cache affinity, KV cache offloading to CPU memory for long-running tasks, and disaggregated serving that separates prefill and decode phases to improve efficiency.
A significant portion of the talk focuses on flow control, which allows for shared GPU pools with guaranteed Service Level Objectives (SLOs) by using saturation detectors and priority-based policies to manage queues, prevent starvation of high-priority traffic, and handle batch inference alongside real-time requests.
Griffith concludes by emphasizing the importance of monitoring metrics, providing a decision map for benchmarking configurations, and highlighting how these capabilities enable a robust "Model as a Service" platform across multi-cluster environments.

# Main Points

|   # | Main point                                                                                                                                                                  |
| --: | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | LMD is designed to scale inference by managing routing decisions across multiple pods and GPUs to optimize latency and token usage.                                         |
|   2 | The system fits into the Kubernetes ecosystem by using resources like Endpoint Picker, Inference Pool, Gateway, and HTTP Route to determine pod selection.                  |
|   3 | The Endpoint Picker operates by filtering, scoring, and picking the best pod based on estimated KV cache affinity and current load.                                         |
|   4 | Intelligent routing leverages shared prefixes in requests to route traffic to pods likely holding the relevant KV cache, reducing prefill computation costs.                |
|   5 | A trade-off exists between prefix cache affinity and load balancing, which can be managed by adding token load scores to prevent hot pods.                                  |
|   6 | KV cache offloading allows long-running conversations to move cache data from GPU memory to CPU memory, preventing recomputation while freeing GPU resources.               |
|   7 | Disaggregated serving separates prefill and decode phases, allowing LMD to score pods for each phase and manage cache transfer between them.                                |
|   8 | LMD supports multimodal workloads including images and audio, as well as wide expert parallelism for spreading mixture-of-experts models across nodes.                      |
|   9 | Batch inference is supported via an async processor and batch gateway, enabling file uploads and background job processing with retry mechanisms.                           |
|  10 | Flow control ensures Service Level Objectives (SLOs) are met when sharing GPUs by using priority bands and queues to manage traffic admission.                              |
|  11 | Saturation detectors, such as concurrency or utilization-based methods, determine when to gate requests to prevent GPU oversaturation.                                      |
|  12 | Fairness policies within priority bands include global strict, round robin, and program-aware ordering to manage tenant interactions.                                       |
|  13 | Priority holdback prevents low-priority batch traffic from being admitted when pool saturation exceeds a defined threshold, protecting real-time latency.                   |
|  14 | Additional flow control features include SLO ordering, headroom allocation, quota-based priority, and batch eviction to prioritize high-value traffic.                      |
|  15 | Hybrid emission strategies work well for prefill-decode disaggregation by applying different saturation values to each phase.                                               |
|  16 | Overload handling allows for the eviction and retry of low-priority workloads to maintain performance for critical traffic.                                                 |
|  17 | Monitoring LMD metrics is crucial for tuning, ensuring that routing assumptions align with actual pod performance and cache hits.                                           |
|  18 | A recommended approach for configuration is to start with baseline capacity benchmarks, select a saturation detector, and incrementally add policies while testing changes. |
|  19 | The presenter developed visualization tools and decision maps to aid in learning and debugging the complex distributed system behaviors of LMD.                             |

# Video

[![Video thumbnail](https://img.youtube.com/vi/ixmKvIejJv4/hqdefault.jpg)](https://www.youtube.com/watch?v=ixmKvIejJv4)

[Watch on YouTube](https://www.youtube.com/watch?v=ixmKvIejJv4)
