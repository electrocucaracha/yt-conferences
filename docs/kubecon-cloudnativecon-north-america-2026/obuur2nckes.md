---
layout: default
title: "AI on Kubernetes Is Just a Pod With a GPU (and That's the Problem) - Graziano Casto, Akuity"
nav_order: 203
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: 'Graziano Casto presents a session titled "AI on Kubernetes: Just a Pod with a GPU," explaining that while deploying AI models on Kubernetes is technically similar to standard web applications, it i...'
resource: "https://www.youtube.com/watch?v=obUur2Nckes"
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

Graziano Casto presents a session titled "AI on Kubernetes: Just a Pod with a GPU," explaining that while deploying AI models on Kubernetes is technically similar to standard web applications, it introduces unique operational challenges.
The primary issues discussed are the inefficient allocation of GPU resources, the extended startup times required to download and load large model weights, and the complex resource consumption patterns of LLM requests that render traditional load balancing ineffective.
To address these problems, the speaker highlights community-driven solutions such as Dynamic Resource Allocation (DRA) and HAMi for finer-grained GPU partitioning, Persistent Volume Claims (PVCs) or OCI artifacts for caching model weights, and the LLMD project for KV-cache-aware routing.
Ultimately, the talk concludes that Kubernetes remains a robust foundation for AI workloads, provided that users leverage these emerging tools to manage the specific demands of large language models.

# Main Points

|   # | Main point                                                                                                                                                                                              |
| --: | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | The session compares deploying simple web applications versus AI models on Kubernetes, highlighting that while basic deployment remains similar, specific challenges arise with GPU workloads.          |
|   2 | Deploying a model is fundamentally a standard Kubernetes deployment using a container image, such as VLLM, with arguments specifying the model, like Llama 3.1 8B, and required resources.              |
|   3 | A primary difference is the introduction of GPU resources, which are typically allocated in whole integers, leading to potential over-provisioning if a model does not utilize the full GPU capacity.   |
|   4 | Dynamic Resource Allocation (DRA) is a core Kubernetes component that allows requesting specific device capacities, such as half a GPU, to improve resource efficiency.                                 |
|   5 | Hami acts as a software enforcement layer to ensure models strictly adhere to allocated GPU partitions, while NVIDIA MIG provides hardware-level partitioning for single GPUs.                          |
|   6 | Model startup is slower than web applications because weights must be downloaded from sources like Hugging Face and loaded into GPU memory, a process that takes significant time.                      |
|   7 | Strategies to mitigate slow startup include delaying readiness probes, caching model weights on Persistent Volume Claims (PVCs) for faster subsequent loads, or using OCI artifacts with image volumes. |
|   8 | LLM requests vary significantly in computational weight based on context length, making standard round-robin load balancing ineffective for maintaining chat context.                                   |
|   9 | The concept of KV cache requires routing requests to the specific GPU or partition where the chat context resides to ensure continuity in multi-turn conversations.                                     |
|  10 | LLMD is a CNCF sandbox project that provides KV cache-aware routing, ensuring requests land on the correct GPU slice to maintain context.                                                               |
|  11 | LLMD is built upon the Gateway API inference extension, a Kubernetes special interest group component designed to handle these specific inference routing needs.                                        |
|  12 | Kubernetes remains a valid foundation for running AI models, but the ecosystem is evolving with projects like Hami, DRA, and LLMD to address the unique requirements of AI workloads.                   |
|  13 | The speaker, Graziano Casto, is a developer advocate at Acuity, a co-chair for the Tag Developer Experience, and a Kubernetes blog maintainer.                                                          |
|  14 | A GitHub repository is available for running a first model on Kubernetes locally using Minikube, allowing users to test these concepts on their own machines.                                           |

# Video

[![Video thumbnail](https://img.youtube.com/vi/obUur2Nckes/hqdefault.jpg)](https://www.youtube.com/watch?v=obUur2Nckes)

[Watch on YouTube](https://www.youtube.com/watch?v=obUur2Nckes)
