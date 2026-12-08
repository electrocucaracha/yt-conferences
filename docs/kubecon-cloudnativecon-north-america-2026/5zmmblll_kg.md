---
layout: default
title: "What the Docs Don't Tell You: A Telecom's Year... YoungJoon Jeong, AWS & Seol Heo, LG Uplus Corp."
nav_order: 223
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "This presentation by AWS and LG Uplus details strategies for optimizing cache-aware LLM inference on Kubernetes, focusing on reducing Time to First Token (TTFT) and increasing KV cache hit rates."
resource: "https://www.youtube.com/watch?v=5zMMBlLl_kg"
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

This presentation by AWS and LG Uplus details strategies for optimizing cache-aware LLM inference on Kubernetes, focusing on reducing Time to First Token (TTFT) and increasing KV cache hit rates.
The speakers introduce a framework where overall cache efficiency is determined by three multiplicative factors: ceiling (prompt structure), placement (routing logic), and survival (memory capacity).
LG Uplus demonstrated that initial load-based routing caused cache misses by scattering identical prefixes across different pods; switching to prefix-aware routing based on KV cache events improved the hit rate from 71.6% to 87.7%.
Further optimizations included restructuring prompts to place static content first to maximize prefix matching and adding a 240 GB DRAM tier to retain evicted cache blocks, which pushed the hit rate to 95.4% and reduced TTFT from over 5 seconds to 2.09 seconds.
Finally, by tuning execution slots to manage queue latency and implementing prefill-decode disaggregation with RDMA for fast KV transfer, they achieved a TTFT of 0.39 seconds, highlighting that continuous monitoring of shifting bottlenecks is essential for high-performance LLM serving.

# Main Points

|   # | Main point                                                                                                                                                                   |
| --: | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | The presentation covers cache-aware LLM inference on Kubernetes, focusing on five layers: semantic cache, endpoint picker, prefix cache, KV tier, and PD transfer.           |
|   2 | Only three of the five layers are actual caches; the endpoint picker and PD transfer are routing and transfer mechanisms.                                                    |
|   3 | Agent workloads repeat conversation history, making token-level repetition the primary opportunity for KV cache hits rather than semantic matching.                          |
|   4 | KV hit rate is determined by three factors: ceiling (prompt structure), placement (routing), and survival (memory capacity).                                                 |
|   5 | Prompt layout sets the cache ceiling; stable content must be placed first, as small changes near the start invalidate subsequent blocks.                                     |
|   6 | Load-aware routing alone yields low hit rates because requests may land on different replicas; prefix-aware routing directs requests to pods holding the relevant KV cache.  |
|   7 | LG Uplus improved KV hit rate from 71.6% to 95.4% by combining prefix-aware routing, DRAM-based cache retention, and self-describing KV events.                              |
|   8 | Adding 240 GB of DRAM per pod allowed evicted GPU cache blocks to be retained, turning potential misses into slower hits.                                                    |
|   9 | Time to First Token (TTFT) was reduced from over 5 seconds to 0.39 seconds by optimizing both prefill time and queue waiting time.                                           |
|  10 | Once prefill is optimized via caching, queue latency becomes the bottleneck; tuning max number sequences to 24 balanced queue latency and cache capacity.                    |
|  11 | Prefill-decode disaggregation isolates compute-heavy prefill from latency-sensitive decode, reducing inter-token latency by 72% but decreasing generation throughput by 30%. |
|  12 | InfiniBand RDMA via NIXL is essential for fast KV cache transfer in disaggregated architectures; standard Ethernet negates benefits.                                         |
|  13 | The semantic cache at the gateway skips model calls entirely for exact matches, while KV cache reuses exact tokens for faster prefill.                                       |
|  14 | Routing decisions must consider KV cache locality to avoid duplicating data across pods and causing premature eviction from GPU memory.                                      |
|  15 | The final architecture uses 16 VLLM replicas with 2 GPUs each, a CPU tier with 240 GB DRAM, and an LLM gateway with Envoy and LMD router.                                    |
|  16 | Key metrics improved include P95 TTFT dropping from 12.5 seconds to 2.09 seconds, then to 0.39 seconds after slot tuning.                                                    |
|  17 | The playbook emphasizes measuring baseline ceilings, calibrating prefill throughput, and monitoring preemption while adjusting execution slots.                              |
|  18 | Future steps include cascading between small and large models, rolling out new routing policies behind feature gates, and sharing calibration data upstream.                 |
|  19 | Each of the three hit rate factors (ceiling, placement, survival) requires a dedicated owner to ensure continuous optimization.                                              |
|  20 | The team recommends comparing hit rate and TTFT P95 before and after any routing changes to validate improvements.                                                           |

# Video

[![Video thumbnail](https://img.youtube.com/vi/5zMMBlLl_kg/hqdefault.jpg)](https://www.youtube.com/watch?v=5zMMBlLl_kg)

[Watch on YouTube](https://www.youtube.com/watch?v=5zMMBlLl_kg)
