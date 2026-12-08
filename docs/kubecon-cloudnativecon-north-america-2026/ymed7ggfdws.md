---
layout: default
title: "From Fine-Tuning to Production: Scaling... Ashok Chandrasekar, Google & Navjot Singh, Shopify"
nav_order: 327
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: 'Shopify and Google collaborated to optimize the inference performance of "Pulse," an AI agent that generates proactive commerce recommendations for merchants.'
resource: "https://www.youtube.com/watch?v=ymeD7ggFDWs"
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

Shopify and Google collaborated to optimize the inference performance of "Pulse," an AI agent that generates proactive commerce recommendations for merchants.
The team utilized the open-source Inference Perf tool to conduct rigorous load testing, simulating production workloads by replaying sequential model calls with growing context histories and simulated tool latencies.
This approach allowed them to determine the optimal GPU topology and serving configurations, maximizing the number of research conversations completed per hour within a fixed budget of 384 GPUs.
Inference Perf ensures reliability and reproducibility by addressing common benchmarking issues such as sampling variance, dataset drift, and unreliable load generation through a multiprocess architecture.
Additionally, the tool supports diverse agentic workloads via features like OpenTelemetry trace replay, synthetic data generation, and a standardized workload catalog, enabling accurate simulation of complex, real-world inference scenarios.

# Main Points

|   # | Main point                                                                                                                                                 |
| --: | ---------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | Shopify uses the Pulse agent to generate proactive merchant recommendations, prioritizing throughput over latency for batch research jobs.                 |
|   2 | The Flywheel platform at Shopify improves models by defining ground truth, calibrating LLM judges, and fine-tuning open models to beat frontier baselines. |
|   3 | Inference perf is used to load test Pulse by simulating sequential model calls, growing context history, and tool call latencies.                          |
|   4 | The conversation replay generator creates seeded, deterministic workloads with specific turn counts and wait times to replicate production behavior.       |
|   5 | Load tests run as Kubernetes jobs, capturing server and GPU telemetry such as queue depth, KV cache usage, and preemptions.                                |
|   6 | Results are analyzed to find the optimal concurrency level that maximizes conversations per hour while minimizing errors and queuing pressure.             |
|   7 | For a budget of 384 GPUs, inference perf helped determine the optimal topology and settings for a Qwen 3.5 14B model on H100s.                             |
|   8 | Inference perf prioritizes reliability by using a multiprocess architecture to avoid the GIL limitations of single-process Python benchmarks.              |
|   9 | The tool addresses sampling variance and dataset drift issues found in other benchmarking tools that can skew throughput results.                          |
|  10 | Reproducibility is ensured through a workload catalog that codifies real-world characteristics like input/output lengths and turn distributions.           |
|  11 | Inference perf supports various agentic workload simulations, including OpenTelemetry trace replay and synthetic agentic trace generation.                 |
|  12 | The tool handles complex scenarios like context compaction and sub-agent fan-out to accurately test long-running coding and research sessions.             |
|  13 | Metrics include time to first output token versus time to actual first token to distinguish reasoning latency from response latency.                       |
|  14 | Inference perf integrates with LLMd to measure performance improvements from features like prefix-aware routing and KV cache offloading.                   |
|  15 | The project is open source, with dashboards available on prism.llmd.ai for public benchmark results and comparisons.                                       |

# Video

[![Video thumbnail](https://img.youtube.com/vi/ymeD7ggFDWs/hqdefault.jpg)](https://www.youtube.com/watch?v=ymeD7ggFDWs)

[Watch on YouTube](https://www.youtube.com/watch?v=ymeD7ggFDWs)
