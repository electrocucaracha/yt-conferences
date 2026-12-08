---
layout: default
title: "Beyond Model Serving: Running Production LLMs on... Johnu George, Nutanix & Jooho lee, Red Hat"
nav_order: 269
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Jonno George and Joel Lee discuss how KServe facilitates the deployment of production-grade Large Language Models (LLMs) on Kubernetes by addressing unique challenges such as traffic scaling, GPU r..."
resource: "https://www.youtube.com/watch?v=WPukEewRCOI"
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

Jonno George and Joel Lee discuss how KServe facilitates the deployment of production-grade Large Language Models (LLMs) on Kubernetes by addressing unique challenges such as traffic scaling, GPU resource management, and latency consistency.
Unlike traditional predictive AI, LLMs require specialized handling for token generation, KV cache memory usage, and long-running requests, necessitating inference-aware routing and disaggregated serving.
KServe introduces a new LLM Inference Service API that integrates with the LMD ecosystem to manage complex topologies, including separate prefill and decode pools, multi-node parallelism, and advanced auto-scaling based on metrics like waiting queue depth rather than simple GPU utilization.
The platform simplifies deployment by abstracting underlying Kubernetes resources, allowing users to define serving configurations via a single YAML file while KServe handles the creation of gateways, schedulers, and workload controllers.
Key production patterns covered include optimizing cold starts through model caching, managing timeouts to prevent retry storms, and utilizing LoRA adapters for memory efficiency, with KServe aiming to become a unified inference layer for both generative and predictive AI workloads.

# Main Points

|   # | Main point                                                                                                                                                         |
| --: | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
|   1 | Running production LLMs on Kubernetes requires managing traffic scaling, GPU resources, and latency, which differs from traditional predictive AI.                 |
|   2 | KServe provides a Kubernetes-native API called Inference Service for predictive models and a new LLM Inference Service API for generative AI workloads.            |
|   3 | LLM workloads are stateful due to KV cache usage and long request durations, necessitating inference-aware routing and specialized scheduling.                     |
|   4 | KServe integrates with the LMD distributed inference serving stack to handle high-performance LLM workloads and efficient GPU utilization.                         |
|   5 | The LLM Inference Service API allows users to define serving topologies, including single-node, multi-node, and disaggregated prefill-decode pools.                |
|   6 | KServe manages underlying Kubernetes resources such as gateways, schedulers, and routing components, abstracting complexity from the user.                         |
|   7 | Inference-aware routing uses metrics like prefix cache matches, queue depth, and KV cache usage to select the optimal model replica for each request.              |
|   8 | Disaggregated serving separates prefill and decode phases into independent pools to ensure consistent Time To First Token (TTFT) and Time Per Output Token (TPOT). |
|   9 | Multi-node setups support pipeline and tensor parallelism across multiple GPUs and nodes, utilizing leader-worker sets for large model deployment.                 |
|  10 | Auto-scaling should rely on waiting queue metrics rather than GPU utilization to accurately reflect load during traffic bursts.                                    |
|  11 | Cold start times can be reduced by caching model weights locally and using snapshot-restore technologies to minimize startup delays.                               |
|  12 | Model updates can be managed via canary deployments, while shared KV cache pools help maintain low latency for new model versions.                                 |
|  13 | LoRA adapters allow multiple fine-tuned models to share a single base model container, significantly saving GPU memory.                                            |
|  14 | Timeout configurations must be carefully aligned across clients, gateways, and backends to prevent retry storms that overwhelm GPU resources.                      |
|  15 | KServe aims to be a unified inference layer for both predictive and generative AI, with future focus on agentic workloads and efficient routing.                   |
|  16 | KV cache offloading to external storage is supported through standard interfaces, with routing components aware of cache locations for efficient request handling. |

# Video

[![Video thumbnail](https://img.youtube.com/vi/WPukEewRCOI/hqdefault.jpg)](https://www.youtube.com/watch?v=WPukEewRCOI)

[Watch on YouTube](https://www.youtube.com/watch?v=WPukEewRCOI)
