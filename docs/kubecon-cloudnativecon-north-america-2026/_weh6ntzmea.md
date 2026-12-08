---
layout: default
title: "The Local AI Renaissance - Jason Stryker, Capital One"
nav_order: 28
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: 'Jason Striker, a software engineering lead at Capital One, presents a personal perspective on the "renaissance" of local AI, arguing that recent advancements in model efficiency, open-source licens...'
resource: "https://www.youtube.com/watch?v=_weh6ntzmEA"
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

Jason Striker, a software engineering lead at Capital One, presents a personal perspective on the "renaissance" of local AI, arguing that recent advancements in model efficiency, open-source licensing, and inference harnesses have made running AI locally viable for everyday users.
He distinguishes between professional AI engineering and practical home-lab tinkering, emphasizing that modern local models now offer sufficient intelligence for daily tasks without the privacy and cost concerns of frontier cloud services.
Striker demonstrates a fully local, offline stack on a laptop equipped with a 16GB GPU, utilizing Kubernetes, the CNCF project KServe, and the Llama CPP inference engine to run open-weight models like Gemma 4.
He highlights that while Llama CPP is excellent for understanding the technology, it faces significant concurrency limitations due to VRAM constraints, leading him to recommend VLLM as a more robust solution for agentic workloads.
Ultimately, he concludes that the primary barrier to widespread local AI adoption is no longer software or model quality, but rather the physical hardware limitation of GPU memory, urging the community to embrace open-source tools and understand the underlying infrastructure to unlock new levels of creativity and privacy.

# Main Points

|   # | Main point                                                                                                                                                    |
| --: | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | The speaker is a software engineering team lead at Capital One who manages Kubernetes infrastructure and uses CNCF software.                                  |
|   2 | The talk focuses on local AI in a home lab context rather than professional AI development or corporate use cases.                                            |
|   3 | The speaker identifies as a "Neapolitan nerd" with interests in licensing, Nix, and AI.                                                                       |
|   4 | A "renaissance" in local AI is occurring because models, harnesses, and licenses have improved significantly.                                                 |
|   5 | Local models now offer competitive performance compared to frontier models for many tasks, reducing the need to settle for inferior local options.            |
|   6 | Model intelligence is not solely determined by parameter count; smaller models like Gemma 4 can outperform larger predecessors in coding and math benchmarks. |
|   7 | GPU prices have skyrocketed, making it a good time to own existing hardware but a difficult time to purchase new GPUs.                                        |
|   8 | Open-source licensing for model weights has improved, with models like Qwen and Gemma adopting standard licenses such as Apache.                              |
|   9 | Quantization allows larger models to fit on local hardware with a slight loss in fidelity, which is often acceptable for practical use.                       |
|  10 | The speaker uses a laptop with a 16GB VRAM GPU to run a local Kubernetes cluster and the KServe CNCF project for inference.                                   |
|  11 | A live demo demonstrated running a local AI model with no internet connection, achieving 33 tokens per second using Llama CPP.                                |
|  12 | The stack includes OpenCode as the harness, KServe as the abstraction layer, and Llama CPP as the inference engine.                                           |
|  13 | Llama CPP is described as a tinkerer's tool that helps understand the inference stack but has limitations with concurrent sessions.                           |
|  14 | VRAM is the primary constraint for local AI, as concurrent agentic workloads require significant memory for key-value caches.                                 |
|  15 | VLLM is recommended as a professional-grade inference engine that handles concurrency and memory management more efficiently than Llama CPP.                  |
|  16 | Spilling over into system RAM causes significant performance degradation, dropping speeds from 30 to 3 tokens per second.                                     |
|  17 | The speaker adopts a hybrid approach, keeping the "brain" local for privacy and using hosted open-weight models for heavy agentic workloads.                  |
|  18 | Local AI removes token economics, enabling always-on services and new use cases without subscription costs.                                                   |
|  19 | The bottleneck for local AI is now hardware (VRAM) rather than software, as tools like vLLM and KServe optimize resource usage.                               |
|  20 | The industry is trending toward edge computing and local models to reduce latency and increase privacy.                                                       |
|  21 | Harnesses are becoming more complex, allowing routing to specialized models for specific tasks like classification or CAD.                                    |
|  22 | The speaker plans to fine-tune models for Nix development as a next step in their home lab experiments.                                                       |
|  23 | The talk encourages running Kubernetes and KServe locally to understand the technology and leverage open-source tools.                                        |

# Video

[![Video thumbnail](https://img.youtube.com/vi/_weh6ntzmEA/hqdefault.jpg)](https://www.youtube.com/watch?v=_weh6ntzmEA)

[Watch on YouTube](https://www.youtube.com/watch?v=_weh6ntzmEA)
