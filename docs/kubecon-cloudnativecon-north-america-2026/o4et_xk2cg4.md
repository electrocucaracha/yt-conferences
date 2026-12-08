---
layout: default
title: "llm-d 1.0 Production-Grade Inference for Cloud-Native AI - Carlos Costa, IBM Research & Robert Shaw"
nav_order: 77
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Carlos Costa from IBM Research introduces LLM D, an open-source project designed to solve the complex orchestration challenges of scaling large language model inference on Kubernetes."
resource: "https://www.youtube.com/watch?v=O4Et_Xk2Cg4"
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

Carlos Costa from IBM Research introduces LLM D, an open-source project designed to solve the complex orchestration challenges of scaling large language model inference on Kubernetes.
As open-weight models rapidly close the quality gap with frontier systems, enterprises seek self-hosted solutions to control costs and data, but deploying these models at scale requires sophisticated management of KV cache reuse, load balancing, and multi-node coordination.
LLM D addresses this by building on Kubernetes standards to provide a modular, hardware-agnostic stack that supports features like KV-aware routing, disaggregated prefill-decode, and native KV offloading.
The project has gained significant industry adoption, with over 500 contributors and production deployments by major companies like Google, Mistral, and Tesla, who have reported substantial improvements in throughput and latency.
A key case study from IBM demonstrated that LLM D enabled the self-hosting of complex agentic workloads on 500 H100 GPUs, achieving six times the required token throughput and significantly reducing API costs.
The recent launch of LLM D 1.0 introduces critical "day two" operational features, including multi-tenant quality of service, high-availability routing, and coordinated rollouts, ensuring stable, low-latency performance for diverse user tiers.
A live demo illustrated how LLM D’s router and flow control mechanisms can double throughput and improve KV cache hit rates to 75% compared to standard Kubernetes round-robin, while prioritizing paid users without degrading service for free tiers.

# Main Points

|   # | Main point                                                                                                                                                                              |
| --: | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | The open-weight model race is accelerating, with a new model dropping every 11 days and closing the quality gap with frontier-class models.                                             |
|   2 | Enterprises are increasingly asking if they can self-host open-weight models to control costs and data, but scaling inference as a service remains a complex orchestration problem.     |
|   3 | LLM D was born to solve this by treating inference scaling as an orchestration challenge, leveraging Kubernetes standards for multi-tenant support, rollouts, and downtime management.  |
|   4 | Key technical challenges include routing based on KV reuse and load, gang scheduling for pods, and managing KV state across multiple memory and storage tiers.                          |
|   5 | LLM D builds on Kubernetes open standards, extending features like the inference gateway, leader worker sets for MOE support, and disaggregated sets for PD disaggregation.             |
|   6 | The project supports over eight types of hardware accelerators and multiple clouds, adhering to a design principle of modularity and vendor neutrality.                                 |
|   7 | LLM D introduces "well-lit paths" to reduce the pain of tuning inference stacks, providing deployable blueprints for optimal performance from experimentation to production.            |
|   8 | Recent well-lit paths include intelligent inference schedulers, KV cache management, flow control, and agentic patterns to handle agent-driven inference pressure.                      |
|   9 | Production validation includes Google Gemini using KV-aware routing for latency improvements, Mistral deploying in production, and Digital Ocean basing its inference service on LLM D. |
|  10 | Tesla demonstrated three times more throughput using KV routing, and IBM validated LLM D for internal agentic workloads, achieving significant cost savings.                            |
|  11 | IBM Research deployed LLM D on over 500 H100 GPUs to serve MOE models, supporting 3,000 concurrent agents and producing 6 million tokens per minute.                                    |
|  12 | LLM D has over 500 contributors and more than 25 contributing companies, reflecting a strong community-driven approach to solving inference challenges.                                 |
|  13 | LLM D 1.0 was launched recently, focusing on "day two" operations such as multi-tenant QoS, high availability, and coordinated PD rollouts to maintain service without downtime.        |
|  14 | The 1.0 release includes a stable V1 API, priority and fairness flow control, and enhanced agent support with session and turn affinity features.                                       |
|  15 | A live demo showed 1,000 agents running on 25 Kubernetes nodes, where enabling the LLM D router doubled throughput and increased KV cache hit rates to 75%.                             |
|  16 | Flow control in the demo ensured that premium users received guaranteed low-latency experiences while free users still received service, optimizing resource allocation.                |
|  17 | The full stack integrates agent substrates, LLM D router, flow control, and model engines like VLLM and SGLang on various hardware accelerators.                                        |
|  18 | Future roadmap items include enhanced agent tech support, operational intelligence, and increased automation to simplify the tuning and deployment process.                             |
|  19 | The project encourages community participation to test, break, and improve the system, acknowledging that the field is evolving rapidly and the project is just beginning.              |

# Video

[![Video thumbnail](https://img.youtube.com/vi/O4Et_Xk2Cg4/hqdefault.jpg)](https://www.youtube.com/watch?v=O4Et_Xk2Cg4)

[Watch on YouTube](https://www.youtube.com/watch?v=O4Et_Xk2Cg4)
