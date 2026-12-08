---
layout: default
title: "Minting Your Own Tokens: The Server Side... Suraj Deshmukh, Coreweave & Nilekh Chaudhari, Microsoft"
nav_order: 2
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "This hands-on session, led by Suraj Dhok from Core and Nille from Microsoft, explores the server-side mechanics of LLM inference using the vLLM engine on Kubernetes."
resource: "https://www.youtube.com/watch?v=-K-WIJVoYpM"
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

This hands-on session, led by Suraj Dhok from Core and Nille from Microsoft, explores the server-side mechanics of LLM inference using the vLLM engine on Kubernetes.
The presenters guide attendees through a series of labs that demonstrate how to deploy models of varying sizes, starting with a single GPU and progressing to multi-GPU configurations.
Key concepts covered include the distinction between prefill and decode phases, the critical role of KV cache management, and the impact of concurrency on system throughput and latency.
The session highlights the trade-offs between tensor parallelism, which splits model layers across GPUs on the same node for high-speed communication, and pipeline parallelism, which distributes layers across different nodes using slower network links.
By analyzing metrics such as time to first token and tokens per second via Grafana and NVIDIA DCGM, the speakers illustrate how hardware interconnects and deployment strategies significantly influence performance, emphasizing that optimal inference serving requires careful tuning based on specific workload characteristics and available infrastructure.

# Main Points

|   # | Main point                                                                                                                                    |
| --: | --------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | The session covers server-side token economy concepts, including time to first token, output tokens, and output rate.                         |
|   2 | Key production considerations include KV cache management, server concurrency limits, and GPU interconnect bandwidth.                         |
|   3 | The workshop uses four labs to demonstrate deploying models on one GPU, two GPUs on one node, two nodes, and disaggregated serving.           |
|   4 | Participants receive a workspace with a quota of two GPUs and pre-downloaded models to avoid network delays.                                  |
|   5 | VLLM is an open-source inference engine that loads model weights and serves OpenAI-compatible APIs.                                           |
|   6 | VLLM architecture consists of an API server, an engine core for scheduling and KV cache, and GPU workers.                                     |
|   7 | The prefill stage processes the entire prompt to generate the first token, while the decode stage generates subsequent tokens one by one.     |
|   8 | KV cache stores key-value pairs to avoid recomputation, with size dependent on model parameters and sequence length.                          |
|   9 | Higher concurrency increases total throughput but may increase individual user latency and time to first token.                               |
|  10 | Tensor parallelism splits model layers across multiple GPUs on the same node, requiring fast interconnects like PCIe or NVLink.               |
|  11 | Pipeline parallelism splits model layers across different nodes, tolerating slower interconnects like TCP due to less frequent communication. |
|  12 | Leader Worker Set is a Kubernetes controller used to manage multi-node deployments with a leader and worker pods.                             |
|  13 | GPU utilization alone does not indicate system performance; waiting requests and latency are more critical metrics.                           |
|  14 | Reasoning models consume token budgets for internal reasoning steps, which must be accounted for in output limits.                            |
|  15 | Temperature controls the randomness of token generation, with lower values producing more consistent outputs.                                 |
|  16 | Disaggregated serving separates prefill and decode stages onto different GPUs to optimize resource usage.                                     |
|  17 | Model size in billions of parameters roughly doubles to estimate the required memory in gigabytes for BF16 precision.                         |
|  18 | Sticky sessions and KV cache reuse strategies can reduce time to first token for repeated user interactions.                                  |
|  19 | Hardware heterogeneity, such as mixing different GPU models, is generally not supported for parallel inference tasks.                         |
|  20 | Performance tuning requires balancing throughput and latency based on specific use cases and expected traffic patterns.                       |

# Video

[![Video thumbnail](https://img.youtube.com/vi/-K-WIJVoYpM/hqdefault.jpg)](https://www.youtube.com/watch?v=-K-WIJVoYpM)

[Watch on YouTube](https://www.youtube.com/watch?v=-K-WIJVoYpM)
