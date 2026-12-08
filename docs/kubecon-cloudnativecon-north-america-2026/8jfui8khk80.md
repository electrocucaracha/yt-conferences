---
layout: default
title: "Turning Apple Silicon into Production GPU Nodes... Christopher Maher, Ashley Furniture Industries"
nav_order: 224
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Chris Maher, Director of AI and ML Operations at Ashley Furniture Industries, presents a solution for integrating Apple Silicon Macs into Kubernetes clusters for LLM inference using his open-source..."
resource: "https://www.youtube.com/watch?v=8jFui8KHK80"
youtube_stats:
  view_count: 198
  like_count: 8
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

Chris Maher, Director of AI and ML Operations at Ashley Furniture Industries, presents a solution for integrating Apple Silicon Macs into Kubernetes clusters for LLM inference using his open-source project, LLM Cube.
He addresses the challenge that Metal GPUs are not accessible within Linux containers by deploying a native agent on the Mac that runs inference engines directly on the host and publishes endpoint slices to the cluster, allowing standard Kubernetes services to route traffic to the Mac as if it were a standard GPU node.
The presentation highlights a critical lesson learned from a system crash caused by unified memory overcommitment, leading to the implementation of a "fail closed" admission control mechanism that strictly validates available memory before starting models to prevent host instability.
Performance benchmarks demonstrate that while discrete GPUs excel in compute-bound prefill tasks, Apple Silicon’s unified memory architecture provides superior decode speeds and significantly larger context windows, making it ideal for memory-intensive workloads.
Finally, Maher showcases live demos of seamless failover between Mac and NVIDIA nodes, the use of speculative decoding engines like TensorRT for speed improvements, and the practical application of this setup for secure, on-premise inference in environments where data cannot leave the local network.

# Main Points

|   # | Main point                                                                                                                                                                                                |
| --: | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | Chris Maher, Director of AI and ML Operations at Ashley Furniture, presented a method for using Apple Silicon Macs as production GPU nodes for LLM inference on Kubernetes.                               |
|   2 | The solution, LLM Cube, addresses the inability to run Metal inside Linux containers by using a native agent on the Mac that publishes endpoint slices to the cluster.                                    |
|   3 | A live demo successfully joined an M6 MacBook Pro to a remote Kubernetes cluster, allowing it to serve inference requests alongside NVIDIA GB10 nodes.                                                    |
|   4 | The architecture uses a single operator and CRDs for both standard Kubernetes pods and Mac-based agents, ensuring clients see a unified OpenAI-compatible endpoint.                                       |
|   5 | Health checks are managed by the agent on the Mac, which monitors the engine every 30 seconds and withdraws the endpoint upon failure to maintain cluster integrity.                                      |
|   6 | A critical lesson from a system crash on June 9th led to implementing a "fail closed" memory check, where the agent refuses to start models if it cannot verify sufficient available RAM.                 |
|   7 | Unified memory on Apple Silicon allows for larger context windows (e.g., 131k tokens) compared to discrete GPUs with limited VRAM, though discrete cards often outperform in compute-bound prefill tasks. |
|   8 | Benchmarking showed the M5 Max achieved approximately 24.2 tokens per second for decode, while discrete RTX 5060 Ti GPUs were faster in prefill but limited by total memory capacity.                     |
|   9 | Speculative decoding using a draft model increased throughput by 2x with llama.cpp, while the TensorFold engine achieved 4x to 10x speedups over plain llama.cpp on the same hardware.                    |
|  10 | Observability is maintained through a single PodMonitor that scrapes metrics from both standard pods and Mac relay pods, feeding into a unified Grafana dashboard.                                        |
|  11 | The agent is signed, notarized, and installed via Homebrew, with a trust boundary that limits its write permissions to ensure security.                                                                   |
|  12 | Failover testing demonstrated that when a Mac node went offline, traffic automatically shifted to NVIDIA nodes without disrupting the end user experience.                                                |
|  13 | The project is designed for teams with security requirements to keep data local, offering a viable alternative to expensive GPU clusters for small to mid-size enterprises.                               |
|  14 | LLM Cube supports multiple runtimes including llama.cpp, MLX, TensorFlow, vLLM, and SGLang, treating the runtime as a configurable field rather than a separate fork.                                     |
|  15 | The presenter emphasized building in the open and encouraged the community to adopt the agent pattern for other non-containerizable accelerators.                                                         |

# Video

[![Video thumbnail](https://img.youtube.com/vi/8jFui8KHK80/hqdefault.jpg)](https://www.youtube.com/watch?v=8jFui8KHK80)

[Watch on YouTube](https://www.youtube.com/watch?v=8jFui8KHK80)
