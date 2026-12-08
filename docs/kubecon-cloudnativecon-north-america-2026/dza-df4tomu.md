---
layout: default
title: "Free Tokens for Everyone - William Morgan, Buoyant"
nav_order: 37
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "William Morgan, founder of Buoyant, presents K Inference, an open-source project designed to transform GPU-enabled Kubernetes clusters into robust inference platforms."
resource: "https://www.youtube.com/watch?v=DZA-DF4ToMU"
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

William Morgan, founder of Buoyant, presents K Inference, an open-source project designed to transform GPU-enabled Kubernetes clusters into robust inference platforms.
He argues that while running LLMs locally offers significant benefits regarding cost, regulatory compliance, and business criticality, it introduces complex platform challenges such as managing heterogeneous tenant needs and optimizing limited GPU resources.
K Inference addresses these issues by providing a control plane that handles SLO tracking, usage monitoring, and intelligent load balancing, including KV-cache-aware routing to minimize latency.
The system features explicit inference policies that allow administrators to define sophisticated routing rules, such as directing low-complexity prompts to cheaper models or bursting traffic to third-party cloud providers when local capacity is saturated.
Although currently in alpha, the project aims to make inference management feel native to Kubernetes by offering self-service capabilities and guardrails for platform teams.

# Main Points

|   # | Main point                                                                                                                                                                                  |
| --: | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | William Morgan, founder of Buoyant, presented K Inference, an open-source project for running inference on Kubernetes.                                                                      |
|   2 | The talk focuses on platform teams adding inference capabilities to their Kubernetes environments rather than specialized AI companies.                                                     |
|   3 | Inference is defined as running Large Language Models (LLMs), distinct from training, and treated as a standard Kubernetes workload.                                                        |
|   4 | Common inference methods include using third-party providers or running models on self-managed GPUs.                                                                                        |
|   5 | Key reasons for self-hosting inference include cost control, regulatory compliance, specialized use cases, and business criticality.                                                        |
|   6 | Running inference on Kubernetes is described as medium difficulty, with easy parts being open-source software like vLLM and hard parts involving GPU management and floating-point formats. |
|   7 | The basic setup involves acquiring GPUs, selecting a model from Hugging Face, and running vLLM to expose an HTTP endpoint.                                                                  |
|   8 | Scaling inference introduces platform challenges such as managing heterogeneous consumers, limited GPU capacity, and conflicting performance requirements.                                  |
|   9 | K Inference is designed to turn GPU-enabled Kubernetes clusters into a full inference platform with explicit service levels and guardrails.                                                 |
|  10 | The project is open source under the Apache V2 license and currently in alpha status.                                                                                                       |
|  11 | K Inference supports defining Service Level Objectives (SLOs) for metrics like time to first token (TTFT) and tracks usage per tenant.                                                      |
|  12 | Usage tracking emphasizes that for self-hosted GPUs, idle time is the primary cost driver rather than token consumption.                                                                    |
|  13 | Inference policies allow explicit control over request routing, including options to reject requests, switch models, or forward to third-party providers.                                   |
|  14 | Policies can use semantic classifiers to route low-complexity prompts to cheaper models while considering KV cache overlap for performance.                                                 |
|  15 | Burst-to-cloud policies enable forwarding requests to external providers like Bedrock or Databricks when local GPU capacity is saturated.                                                   |
|  16 | Intelligent load balancing with KV cache awareness is critical for achieving fast TTFTs across multiple vLLM endpoints.                                                                     |
|  17 | K Inference documentation and command-line tools are designed to be compatible with agentic AI assistants like Claude for policy validation and development.                                |

# Video

[![Video thumbnail](https://img.youtube.com/vi/DZA-DF4ToMU/hqdefault.jpg)](https://www.youtube.com/watch?v=DZA-DF4ToMU)

[Watch on YouTube](https://www.youtube.com/watch?v=DZA-DF4ToMU)
