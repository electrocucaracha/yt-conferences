---
layout: default
title: "Building Reproducible AgentOps Pipelines with Kubeflow and... Alyssa Goins & Ana Biazetti, Red Hat"
nav_order: 107
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Alyssa Goins and Anna Biazetti from Red Hat present a demo of an end-to-end workflow for building reproducible agent ops pipelines using KubeFlow Pipelines and MLflow."
resource: "https://www.youtube.com/watch?v=YfPu3VJ8Eio"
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

Alyssa Goins and Anna Biazetti from Red Hat present a demo of an end-to-end workflow for building reproducible agent ops pipelines using KubeFlow Pipelines and MLflow.
The solution addresses the high inference costs and latency associated with large language model agents by implementing a continuous optimization flow that utilizes model compression.
The architecture leverages KubeFlow Pipelines for orchestration, MLflow for experiment tracking and metrics observability, and KServe with vLLM for model deployment and benchmarking.
The demonstrated pipeline ingests a base model, establishes a performance baseline, applies GPTQ quantization to compress the model, and then re-evaluates it to verify improvements.
Results from the demo show that the compressed model achieves three times faster time to first token, double the request throughput, and a 37% reduction in memory footprint compared to the original model.

# Main Points

|   # | Main point                                                                                                                                                      |
| --: | --------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | Alyssa Goins and Anna Biazetti from Red Hat presented a demo on building reproducible agent ops pipelines using KubeFlow and MLflow.                            |
|   2 | The primary problem addressed is the high cost and token usage of agents in multi-turn loops interacting with LLMs and tools.                                   |
|   3 | The proposed solution is a continuous optimization flow using model compression to reduce hardware footprint, increase throughput, and lower inference latency. |
|   4 | The architecture utilizes KubeFlow Pipelines for workflow orchestration, MLflow for experiment tracking, and KServe with vLLM for model deployment.             |
|   5 | KubeFlow Pipelines offers a Python-centric SDK and a UI for visualizing the workflow DAG, supporting various MLOps and agent ops scenarios.                     |
|   6 | The pipeline includes steps for ingesting the base model, baseline evaluation, LLM compression, deployment, and final validation.                               |
|   7 | The demo used the Qwen 2.5 Coder 3B model, initially deployed with KServe for inference benchmarking using vLLM bench serve.                                    |
|   8 | Model compression was performed using GPTQ quantization with a W8A8 scheme to optimize the model size and performance.                                          |
|   9 | The pipeline outputs two key artifacts: a metrics artifact for tracking and the compressed model file for deployment.                                           |
|  10 | The KubeFlow Pipelines SDK allows for rapid customization and re-uploading of pipeline steps, such as changing calibration recipes or GPU settings.             |
|  11 | The KubeFlow Pipelines plugin for MLflow, introduced in release 2.17, automatically uploads pipeline runs to MLflow for better visualization.                   |
|  12 | MLflow provides superior console features for experiment organization and metrics observability compared to the KubeFlow Pipelines console.                     |
|  13 | KServe is used to serve both the original and compressed models for comparative benchmarking of performance metrics.                                            |
|  14 | Benchmark results showed the compressed model achieved three times faster time to first token and double the request throughput.                                |
|  15 | The compressed model also reduced the memory footprint by 37% compared to the original model.                                                                   |
|  16 | The workflow demonstrates how to standardize, automate, and govern agent ops scenarios using KubeFlow, KServe, and MLflow.                                      |
|  17 | This approach supports continuous optimization for tasks like model compression, fine-tuning, and data processing in agent operations.                          |

# Video

[![Video thumbnail](https://img.youtube.com/vi/YfPu3VJ8Eio/hqdefault.jpg)](https://www.youtube.com/watch?v=YfPu3VJ8Eio)

[Watch on YouTube](https://www.youtube.com/watch?v=YfPu3VJ8Eio)
