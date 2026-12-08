---
layout: default
title: "Simulate, Evolve, Validate, Ship: AI-Discovered Algorithms for LLM... Jing Chen & Mert Toslali, IBM"
nav_order: 96
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: 'IBM Research presented an AI-native loop titled "Simulate, Evolve, Validate Chip" designed to discover and ship new algorithms for the LLM inference platform LLMD.'
resource: "https://www.youtube.com/watch?v=UooQd0QU7go"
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

IBM Research presented an AI-native loop titled "Simulate, Evolve, Validate Chip" designed to discover and ship new algorithms for the LLM inference platform LLMD.
The process addresses the high cost and time associated with testing new ideas on real GPU clusters by utilizing Bliss, a CPU-based digital twin simulator that is approximately 200 times faster than real inference.
Within this loop, an agentic harness called Noos automatically evolves and rigorously tests new policies, such as improved admission control and flow control mechanisms, to optimize latency for critical requests.
Once promising algorithms are identified in simulation, they are validated on real hardware using a multi-agent translation pipeline that ensures code parity and reliability before being contributed to the LLMD upstream project.
This approach has successfully resulted in the deployment of production-ready plugins, including a probabilistic admission gate and a soft reflective flow control policy, which demonstrated significant improvements in time-to-first-token and end-to-end latency while prioritizing high-priority traffic.

# Main Points

|   # | Main point                                                                                                                                                                                                                      |
| --: | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | The presentation introduces an AI-native loop titled "Simulate, Evolve, Validate Chip" designed to discover and ship new algorithms for LLM serving in the LLMD platform.                                                       |
|   2 | LLMD is a distributed LLM inference platform and CNCF sandbox project that manages inference requests across multiple GPU servers using components like routing and auto-scaling.                                               |
|   3 | Optimizing LLMD is difficult because testing new algorithms on real GPUs is expensive, time-consuming, and limits the number of ideas that can be explored.                                                                     |
|   4 | The proposed loop consists of four stages: simulating, evolving, validating on real hardware, and shipping to the LLMD upstream project.                                                                                        |
|   5 | Bliss is a full-stack CPU-based simulator acting as a digital twin of LLMD and vLLM, running approximately 200 times faster than real GPU inference to enable rapid experimentation.                                            |
|   6 | Noos is an agentic harness that automates the evolution of algorithms by framing hypotheses, designing experiments, building code, and analyzing results in iterative cycles.                                                   |
|   7 | The validation step translates simulated algorithms into LLMD-compatible code using a team of three AI agents: an expert, a writer, and a reviewer to ensure accuracy and reproducibility.                                      |
|   8 | Pre-checks and post-checks are implemented to verify configuration parity between the simulator and real system and to confirm that benchmark results match expected performance gains.                                         |
|   9 | Shipping involves contributing production-ready code to the LLMD community with attached evidence of real-world performance, making the contribution more trustworthy than a simple proposal.                                   |
|  10 | Three new policies have been successfully contributed to the LLMD router, specifically at the admission gate, flow control, and routing levels.                                                                                 |
|  11 | The first example is a probabilistic admission control algorithm that gradually rejects low-priority requests as saturation increases to protect critical traffic, improving critical request time-to-first-token by up to 97%. |
|  12 | The second example is a soft reflective flow control policy that prioritizes critical requests by ordering them before low-priority ones without rejecting any requests, improving critical TTFT by up to 98%.                  |
|  13 | Both algorithms were validated on four H100 GPUs using the Qwen 14B model and various workloads, demonstrating significant latency improvements for critical users.                                                             |
|  14 | The Noos harness uses deterministic tooling and scientific methodology, including hypothesis bundles with negative and ablation arms, to ensure robust and production-ready conclusions.                                        |
|  15 | The system currently requires human oversight for debugging and log analysis, but the goal is to enable continuous, automated tuning of algorithms as workloads evolve.                                                         |
|  16 | All components, including LLMD, the Bliss simulator, and the Noos agentic harness, are open-source projects with available documentation and blog series detailing the development process.                                     |

# Video

[![Video thumbnail](https://img.youtube.com/vi/UooQd0QU7go/hqdefault.jpg)](https://www.youtube.com/watch?v=UooQd0QU7go)

[Watch on YouTube](https://www.youtube.com/watch?v=UooQd0QU7go)
