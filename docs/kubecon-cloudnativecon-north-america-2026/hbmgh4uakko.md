---
layout: default
title: "Beyond One Model per ... Weiqi Sun, Ratnopam Chakrabarti, Ajay Vohra, Vivek Kolasani & Felipe Garcia"
nav_order: 180
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: This tutorial presents an agentic AI pipeline designed to optimize GPU utilization by colocating multiple models on shared hardware while strictly adhering to service level objectives (SLOs).
resource: "https://www.youtube.com/watch?v=HBMGH4uaKKo"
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

This tutorial presents an agentic AI pipeline designed to optimize GPU utilization by colocating multiple models on shared hardware while strictly adhering to service level objectives (SLOs).
The core problem addresses the inefficiency of standard Kubernetes schedulers, which allocate whole GPUs, leading to wasted capacity; the solution leverages NVIDIA’s Multi-Process Service (MPS) to enable concurrent execution with defined compute and memory caps, rather than relying on time-slicing or hardware partitioning like MIG.
The system utilizes a Cloud Skills-based agent that orchestrates a multi-stage process: planning potential placements using a constraint solver, profiling models on real GPUs to establish baselines, and iteratively searching for optimal configurations by measuring interference and adjusting SM caps.
Experimental results on L40S and H100 GPUs demonstrate significant efficiency gains, such as reducing the required GPU count from 19 to 9 for a 15-model fleet, with MPS outperforming time-slicing in latency metrics.
Finally, the validated placements are exported to the Kubernetes AI (KAI) scheduler for deployment, ensuring that the performance observed during the agentic search phase is maintained in the production environment.

# Main Points

|   # | Main point                                                                                                                                                                             |
| --: | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | The tutorial addresses the problem of running multiple models on the fewest number of GPUs while meeting specific service level objectives (SLOs) for each model.                      |
|   2 | A naive approach of assigning one GPU per model or shard often results in insufficient capacity, as standard Kubernetes schedulers allocate whole GPUs rather than fractions.          |
|   3 | GPU sharing mechanisms include time slicing, which serializes processes and leaves idle capacity, and MIG, which isolates hardware at the physical level.                              |
|   4 | CUDA MPS allows concurrent execution of processes by setting caps on streaming multiprocessors (SMs) and memory, rather than reserving fixed resources.                                |
|   5 | When using CUDA MPS, GPU devices must be identified by their unique IDs rather than ordinal numbers to prevent incorrect device mapping and configuration errors.                      |
|   6 | MPS does not provide performance isolation for L2 cache or bus bandwidth, requiring benchmarking to manage interference between colocateed models.                                     |
|   7 | Applications like vLLM must calculate memory utilization based on the available free memory cap rather than the total GPU memory to prevent initialization failures.                   |
|   8 | The solution utilizes an agentic AI pipeline that includes planning, profiling, searching, and certification phases to optimize model placement.                                       |
|   9 | The planning phase uses a constraint solver to generate potential placement combinations based on a user-defined fleet file containing model specs and SLOs.                           |
|  10 | The profiling phase establishes baseline performance metrics for individual models on real GPUs to ground the agent's decision-making process.                                         |
|  11 | The search phase acts as a sub-agent that iteratively tests placement combinations on real GPUs, adjusting parameters like SM caps to meet SLOs within a defined budget.               |
|  12 | Solo profiling is insufficient for determining final placement because colocateed models interfere with each other, increasing latency and memory requirements due to queuing effects. |
|  13 | The agent pipeline uses tools for solving, recalling previous measurements, and measuring real-time performance, with only the measure tool requiring active GPU usage.                |
|  14 | Certified placements are exported to the Kubernetes AI scheduler (KAI) via Helm values files, which include GPU memory requests and MPS environment settings.                          |
|  15 | KAI schedules physical GPU devices based on logical requirements, and the deployment adapter verifies that actual assignments match the intended model groupings.                      |
|  16 | Experimental results on L40S GPUs demonstrated a 53% reduction in GPU usage, fitting 15 models into nine GPUs instead of the nineteen required by a naive approach.                    |
|  17 | Tests on H100 GPUs showed that model colocation can reduce GPU usage from ten to eight for text-only fleets and from eleven to eight for multi-modal fleets.                           |
|  18 | Tuning SM caps is necessary to prevent busy models from monopolizing resources, ensuring that colocateed models meet their latency requirements.                                       |
|  19 | MPS generally provides better performance than time slicing for model colocation because it allows concurrent computation rather than serialized execution.                            |
|  20 | The cost of model colocation is an increase in inter-token latency, typically ranging from 1.3 to 2.3 times compared to running models in isolation.                                   |
|  21 | The solution is open source and supports dynamic online environments, allowing for continuous optimization as traffic patterns and cluster capacity change.                            |

# Video

[![Video thumbnail](https://img.youtube.com/vi/HBMGH4uaKKo/hqdefault.jpg)](https://www.youtube.com/watch?v=HBMGH4uaKKo)

[Watch on YouTube](https://www.youtube.com/watch?v=HBMGH4uaKKo)
