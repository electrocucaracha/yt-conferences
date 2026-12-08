---
layout: default
title: "Choose Your Own Adventure: The Saga of Serving LLM... Whitney Lee, Datadog & Viktor Farcic, Upbound"
nav_order: 49
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "This interactive presentation explores the complexities of serving Large Language Models (LLMs) on Kubernetes, focusing on the trade-offs between cost, performance, and quality."
resource: "https://www.youtube.com/watch?v=gNAANhDs5cc"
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

This interactive presentation explores the complexities of serving Large Language Models (LLMs) on Kubernetes, focusing on the trade-offs between cost, performance, and quality.
The speakers guide the audience through three critical inference serving decisions: choosing between full precision and quantized models to balance memory usage for weights versus the KV cache, selecting between model replication and sharding to optimize GPU communication and memory distribution, and deciding whether to employ speculative decoding to trade compute resources for improved memory bandwidth efficiency.
By deploying two competing configurations—one based on the audience’s votes and the other using the opposite choices—the talk demonstrates that there is no single "correct" answer, as the optimal strategy depends heavily on specific workload characteristics and hardware constraints.
The session concludes by emphasizing that these technical decisions cannot be made in isolation; instead, practitioners must conduct rigorous experiments and monitor real-world metrics to determine which configuration best serves their specific use cases.

# Main Points

|   # | Main point                                                                                                                               |
| --: | ---------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | The talk focuses on serving LLM inference on Kubernetes with goals of speed, cost-effectiveness, and quality.                            |
|   2 | An inference engine is software that runs an LLM and serves requests, with the demo using vLLM.                                          |
|   3 | A model is a prediction engine that predicts the next token based on instructions and conversation history.                              |
|   4 | Models consist of an architecture defining the math strategy and weights encoding knowledge as billions of numbers.                      |
|   5 | Weights are distributed across the model, meaning every prediction uses almost all weights.                                              |
|   6 | Vote one addressed precision versus quantization, where quantization reduces weight fidelity to save GPU memory.                         |
|   7 | Quantization allows more room for KV cache, which stores computations to speed up token generation.                                      |
|   8 | Trade-offs include potential loss in answer quality versus increased capacity for concurrent conversations.                              |
|   9 | Vote two covered replication versus sharding, where replication creates independent model copies per GPU.                                |
|  10 | Sharding splits one model across multiple GPUs, increasing memory for KV cache but requiring fast GPU communication.                     |
|  11 | The choice between replication and sharding depends on request volume, GPU connectivity, and model size.                                 |
|  12 | Vote three discussed speculative decoding, which drafts multiple tokens ahead to improve memory bandwidth efficiency.                    |
|  13 | Inference serving has two phases: prefill, which processes new context in parallel, and decode, which generates tokens sequentially.     |
|  14 | Prefill bottlenecks are usually compute-related, while decode bottlenecks are typically memory bandwidth issues.                         |
|  15 | Speculative decoding trades extra compute for memory bandwidth gains but may not be beneficial under high load.                          |
|  16 | The audience voted for full precision, sharding, and speculative decoding, while the opposite configuration was deployed for comparison. |
|  17 | The audience's configuration resulted in fewer successful requests and lower throughput compared to the opposite setup.                  |
|  18 | The audience's configuration achieved 100% math accuracy, while the opposite setup was faster but less accurate.                         |
|  19 | The presenters emphasized that optimal configurations cannot be determined in advance and require experimentation.                       |
|  20 | Recommendations include running parallel experiments with different parameters and using observability tools like DataDog.               |
|  21 | The demo used Model Plane for deployment and OpenTelemetry for monitoring data sent to DataDog.                                          |

# Video

[![Video thumbnail](https://img.youtube.com/vi/gNAANhDs5cc/hqdefault.jpg)](https://www.youtube.com/watch?v=gNAANhDs5cc)

[Watch on YouTube](https://www.youtube.com/watch?v=gNAANhDs5cc)
