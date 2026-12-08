---
layout: default
title: "Dropping LLM Inference Cost by Two-Thirds with Open Weights and Kubernetes - Omisha Gupta, AWS"
nav_order: 349
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Misha, an AWS Solutions Architect, presents a practitioner’s blueprint for reducing LLM inference costs by two-thirds by replacing expensive proprietary APIs with fine-tuned open-weight models serv..."
resource: "https://www.youtube.com/watch?v=_jb3uLrTa3s"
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

Misha, an AWS Solutions Architect, presents a practitioner’s blueprint for reducing LLM inference costs by two-thirds by replacing expensive proprietary APIs with fine-tuned open-weight models served elastically on Kubernetes.
He argues that for narrow, repetitive tasks like feedback classification, a smaller specialized model outperforms general-purpose frontier models; in his case, fine-tuning a Qwen 3 8B model on 10,000 labeled examples improved accuracy from 56% to 91% while significantly lowering costs.
The technical approach involves using QLoRA for efficient training, merging the adapter into the base model, and applying AWQ quantization to shrink the model size from 16 GB to 5.7 GB, which frees up GPU memory for larger KV caches and higher throughput.
To address the challenge of slow capacity scaling during traffic spikes, he optimized the deployment by compressing container images and baking them into node images, reducing cold-start times from 10 minutes to 4 minutes.
This integrated stack, utilizing Kubernetes, Karpenter, and vLLM with techniques like speculative decoding, achieved a 42% increase in request handling capacity and reduced P95 latency, demonstrating that training a small, owned model is more cost-effective and reliable than relying on larger, less predictable proprietary APIs.

# Main Points

|   # | Main point                                                                                                                                                                   |
| --: | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | Proprietary LLM APIs are expensive at scale, with costs growing one-to-one with traffic and potential instability when providers update models.                              |
|   2 | A classification workload using a general-purpose model achieved only 56% accuracy, while a newer model version performed even worse due to prompt incompatibility.          |
|   3 | Fine-tuning a Qwen 3 8B open-weight model on 10,000 labeled examples increased accuracy to 91% while reducing costs by two-thirds.                                           |
|   4 | Fine-tuning is recommended for narrow, repetitive tasks with available labeled data and high volume, whereas prompting is better for changing tasks or open-ended reasoning. |
|   5 | LoRA and QLoRA techniques allow training small adapters on a single GPU by freezing the base model and compressing weights during training.                                  |
|   6 | Adapters can be served via hot-swapping for multiple variants or merged into the base model for simpler deployment and quantization.                                         |
|   7 | Quantization using AWQ reduced the model size from 16 GB to 5.7 GB, freeing GPU memory for the KV cache and increasing throughput by 42%.                                    |
|   8 | The inference stack utilized VLLM with continuous batching, prefix caching, and speculative decoding to optimize latency and request handling.                               |
|   9 | Kubernetes was used for elastic scaling, with Karpenter launching GPUs from a capped pool and KEDA scaling replicas based on pending request metrics.                        |
|  10 | Initial scaling attempts failed because capacity provisioning was too slow, causing request timeouts despite correct autoscaler decisions.                                   |
|  11 | Scaling speed was improved by compressing container images with ZSTD and baking them into node images to eliminate pull times.                                               |
|  12 | The final setup achieved 91% accuracy at 33% of the original cost, demonstrating that smaller, fine-tuned models outperform larger general-purpose APIs for specific tasks.  |
|  13 | The blueprint emphasizes measuring token consumption, maintaining an evaluation set, and optimizing for predictability over autonomy in bounded LLM calls.                   |

# Video

[![Video thumbnail](https://img.youtube.com/vi/_jb3uLrTa3s/hqdefault.jpg)](https://www.youtube.com/watch?v=_jb3uLrTa3s)

[Watch on YouTube](https://www.youtube.com/watch?v=_jb3uLrTa3s)
