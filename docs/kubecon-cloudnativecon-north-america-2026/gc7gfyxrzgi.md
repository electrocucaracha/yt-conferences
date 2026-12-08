---
layout: default
title: "From GPU to Fleet. The llm-d KV Cache... Vita Bortnikov, IBM Research & Nishtha Jain, Google"
nav_order: 47
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Vita Bortnikov and Nisha Jen from IBM Research and Google Cloud present a session on optimizing LLM inference by leveraging KV cache management, which is critical for agentic workloads that pause a..."
resource: "https://www.youtube.com/watch?v=gC7GfYxrZgI"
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

Vita Bortnikov and Nisha Jen from IBM Research and Google Cloud present a session on optimizing LLM inference by leveraging KV cache management, which is critical for agentic workloads that pause and resume rather than ending.
They explain that caching intermediate tokens avoids costly GPU recomputation, significantly reducing latency and saving resources, especially given the long input sequences typical of agent flows.
The talk details a multi-tiered storage architecture that offloads KV cache from GPU HBM to CPU DRAM and external network storage, such as Luster or IBM Storage Scale, to handle the exploding memory footprint of these workloads.
Key features include peer-to-peer KV cache transfer for faster rehydration and smart, storage-aware routing in the LLMD framework, which ensures requests are directed to nodes holding the necessary cache data.
Benchmark results demonstrate that this approach yields over 50% TCO savings, 60% GPU hour reductions, and sustained high throughput at scale, proving that combining tiered storage with intelligent routing is essential for efficient, large-scale inference.

# Main Points

|   # | Main point                                                                                                                                                  |
| --: | ----------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | KV cache is critical for inference performance, especially in agentic workloads where sessions pause and resume, allowing up to 95% cache reuse.            |
|   2 | Inference consists of prefill and decode stages; caching intermediate tokens avoids redundant prefill computation, saving GPU time and resources.           |
|   3 | Agentic workloads typically feature long inputs and short outputs, making input token computation the primary bottleneck.                                   |
|   4 | Storing KV cache in GPU HBM alone limits concurrency; extending to CPU DRAM and NVMe storage significantly increases sustainable performance.               |
|   5 | Effective KV cache management requires both routing to the correct node and offloading to lower memory tiers.                                               |
|   6 | IBM and Google Cloud contributed KV cache offloading and management features upstream to vLLM and LLMD.                                                     |
|   7 | A new offloading connector in vLLM enables tiered storage from GPU to CPU to storage and supports peer-to-peer sharing.                                     |
|   8 | Peer-to-peer KV cache transfer allows nodes to share cache without additional infrastructure, improving reuse when the original node is busy.               |
|   9 | Peer-to-peer transfer also supports prefill-decode disaggregation by moving tokens between dedicated nodes.                                                 |
|  10 | Agentic workloads with growing input lengths cause KV cache footprints to explode, exceeding GPU HBM capacity.                                              |
|  11 | GPU memory thrashing occurs when models and active buffers consume most HBM, forcing repeated recomputation of KV tensors.                                  |
|  12 | A tiered architecture is recommended: Tier 1 is GPU HBM for active tensors, Tier 2 is CPU DRAM and local SSDs, and Tier 3 is external network storage.      |
|  13 | External network storage, such as Lustre or parallel file systems, scales KV cache from gigabytes to petabytes and is shared across the Kubernetes cluster. |
|  14 | Traditional NFS solutions are bottlenecked by single-stream bandwidth, whereas parallel file systems provide the throughput needed for AI/ML workloads.     |
|  15 | Attaching external storage solutions can result in over 50% TCO savings and approximately 60% reduction in GPU hours spent on recomputation.                |
|  16 | Hybrid models with smart routing achieve 40% faster time to first token and 30% higher QPS compared to baseline configurations.                             |
|  17 | Reading KV cache from external network storage is approximately 10x faster than recomputing it on the GPU.                                                  |
|  18 | Speedup factors decrease with distance from the GPU: HBM offers 40x speedup, DRAM 21x, and network storage 10x over recomputation.                          |
|  19 | In multi-node scenarios, GPU-only caching saturates quickly, while storage offloading with LLMD maintains flat throughput up to 800 concurrent users.       |
|  20 | Storage offloading without storage-aware routing fails at scale, as requests may be routed to pods lacking the necessary KV cache.                          |
|  21 | Combining LLMD storage-aware routing with offloading sustains over 3,000 output tokens per second and handles billions of KV tokens.                        |
|  22 | Configuration involves selecting storage solutions, attaching PVCs, enabling vLLM offloading connectors, and configuring LLMD router endpoints.             |
|  23 | LLMD provides real-time KV events to the router, enabling smart pod affinity and load management.                                                           |
|  24 | The tiered storage layers are complementary, not competing, and are co-designed to work together for optimal performance.                                   |
|  25 | All features are upstreamed in vLLM and LLMD, with guides and community contributions available via the KV Cache SIG.                                       |

# Video

[![Video thumbnail](https://img.youtube.com/vi/gC7GfYxrZgI/hqdefault.jpg)](https://www.youtube.com/watch?v=gC7GfYxrZgI)

[Watch on YouTube](https://www.youtube.com/watch?v=gC7GfYxrZgI)
