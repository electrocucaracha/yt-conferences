---
layout: default
title: "Fine-Tuning a Vision Language Model Across Hundreds of GPUs on Kubernetes - Phelipe Fabres, AWS"
nav_order: 154
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Felipe Fabbri, an AWS Solutions Architect, presented a case study on the challenges of training a visual language model (VLM) for Forlex, a Brazilian legal tech startup, using a cluster of 32 nodes..."
resource: "https://www.youtube.com/watch?v=Pf3Us20bfow"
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

Felipe Fabbri, an AWS Solutions Architect, presented a case study on the challenges of training a visual language model (VLM) for Forlex, a Brazilian legal tech startup, using a cluster of 32 nodes with 256 GPUs.
The session highlighted four critical patterns for managing distributed AI workloads: starting jobs together to prevent stalling, optimizing network communication for fast data transfer, ensuring all nodes remain fed with data to maximize GPU utilization, and implementing robust healing mechanisms for hardware failures.
A key issue involved a GPU overheating, which caused the entire training job to stall, demonstrating that in parallel computations, a single faulty node can halt the entire process and incur significant financial losses.
To address this, the team implemented gang scheduling to ensure all nodes are healthy before starting, optimized the network stack using AWS EFA and Libfabric to maintain consistent throughput regardless of batch size, and utilized a two-tier data storage strategy with S3 and FSx for Lustre to balance cost and performance.
Additionally, they developed a "recovery owner" agent and custom monitoring dashboards to detect thermal trends and automatically replace faulty nodes, ensuring minimal downtime and cost efficiency for the startup’s budget-constrained operations.

# Main Points

|   # | Main point                                                                                                                                                                                |
| --: | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | Felipe Fabbri presented a case study on training a Visual Language Model for Forlex, a Brazilian legal tech startup, using 32 nodes and 256 GPUs on AWS.                                  |
|   2 | The core challenge of parallel distributed training is convergence, where a single faulty node or GPU can stall the entire job and cause significant financial loss.                      |
|   3 | A critical issue identified was a GPU overheating, which caused throttling and stalled the training process, requiring rapid escalation and node replacement.                             |
|   4 | The first key pattern learned is "start together," implemented via gang admission to ensure all nodes are healthy and ready before submitting the job to avoid idle costs.                |
|   5 | The second pattern is "talk fast," focusing on network optimization to maximize data transfer between nodes, which required adjusting AWS EFA and libfabric configurations.               |
|   6 | Network performance degradation was discovered when reducing batch sizes, necessitating deep investigation into pod interfaces, NIC devices, and collective transport layers.             |
|   7 | The third pattern is "feed everyone," ensuring all GPUs remain active to maximize budget efficiency by using partitioners, queues, and Keda for job orchestration.                        |
|   8 | Data management strategy involved using S3 for long-term storage and FSx for Lustre for fast checkpointing, minimizing costs by transferring only necessary data for specific jobs.       |
|   9 | The fourth pattern is "heal," involving proactive monitoring and recovery mechanisms to detect trends before critical failures occur, rather than relying solely on reactive escalation.  |
|  10 | Forlex evolved its model from 3 billion to 1 trillion parameters, scaling from 32 to over 80 nodes while maintaining the same four operational principles.                                |
|  11 | The recovery owner component evolved from a simple job into a full agent responsible for health checks, trend analysis, and automated recovery in the larger pipeline.                    |
|  12 | Effective monitoring using Grafana and custom scripts allowed the team to visualize GPU temperature curves and predict potential overheating issues over time.                            |
|  13 | Kubernetes node scheduling was used to block faulty nodes from receiving new jobs, preventing further stalls while waiting for compatible replacements.                                   |
|  14 | The solution emphasized that distributed training requires understanding the specific network stack and provider implementations to ensure consistent throughput regardless of data size. |
|  15 | Startup budget constraints in Brazil drove the need for high efficiency, where every idle GPU hour represented a direct financial loss that had to be minimized.                          |
|  16 | The training pipeline included four stages: rendering document separation, identifying imperfections like stamps, degrading layers, and reinforcement learning for final output.          |
|  17 | The initial VLM version used an OCR architecture with zero-shot analysis, but the new approach aimed to specialize the model for messy legal documents with handwriting and stamps.       |
|  18 | Collaboration between AWS Solutions Architects and the customer was essential for rapid resolution, with escalations taking approximately 50 minutes for hardware replacement.            |
|  19 | The presentation highlighted that while Kubernetes is common, its implementation varies across clouds, requiring specific tuning for AWS EKS and underlying network devices.              |
|  20 | The goal was to achieve state-of-the-art document analysis for the legal vertical, particularly in Latin America and the Middle East, where document quality varies significantly.        |
|  21 | The team learned that testing communication within pods against the selected provider is crucial to ensure all devices and libraries are properly aligned for performance.                |

# Video

[![Video thumbnail](https://img.youtube.com/vi/Pf3Us20bfow/hqdefault.jpg)](https://www.youtube.com/watch?v=Pf3Us20bfow)

[Watch on YouTube](https://www.youtube.com/watch?v=Pf3Us20bfow)
