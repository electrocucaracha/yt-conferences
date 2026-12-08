---
layout: default
title: "Clueless About The Cost of AI Model Usage? OpenCost+llm-d... Alexander Meijer & Sima Nadler, IBM"
nav_order: 98
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: 'Alex Meyer, an engineer at IBM, presented a talk on the integration of OpenCost and LLMD to address the rising costs and "sticker shock" associated with AI deployments.'
resource: "https://www.youtube.com/watch?v=v0qNmkJSJ8A"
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

Alex Meyer, an engineer at IBM, presented a talk on the integration of OpenCost and LLMD to address the rising costs and "sticker shock" associated with AI deployments.
The presentation framed this initiative as part of AI's transition into a more sustainable, cost-conscious phase, drawing parallels to the early evolution of Kubernetes.
OpenCost, a CNCF incubation project for FinOps, was extended to visualize LLM costs by integrating with LLMD, a distributed inference platform, thereby combining OpenCost’s hardware pricing expertise with LLMD’s token and routing metrics.
The core of the integration involves calculating key metrics such as cost per token and hardware utilization by correlating GPU metrics from DCGM with token counts provided by LLMD.
The system supports two distinct cost attribution methodologies: "allocation," which charges based on requested resources to reflect production costs, and "usage," which charges based on actual consumption to identify inefficiencies.
A live demo on an IBM Research cluster illustrated how these metrics reveal significant idle resources, with some models showing up to 90% idle time, highlighting opportunities for right-sizing and cost optimization.
The roadmap for this integration includes improving GPU allocation accuracy, supporting time slicing, and deepening GPU-specific metrics to empower better financial decision-making and cost-aware model routing.

# Main Points

|   # | Main point                                                                                                                                                    |
| --: | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | Alex Meyer from IBM presented on OpenCost and LLMD integrations to address rising AI infrastructure costs.                                                    |
|   2 | The presentation frames AI cost management as a "Day 2" challenge, comparing current AI spending patterns to early Kubernetes adoption.                       |
|   3 | OpenCost is a CNCF incubation project that standardizes FinOps data for cloud, Kubernetes, and SaaS spend.                                                    |
|   4 | LLMD is a distributed inference platform that manages LLM serving, routing, and token metrics without maintaining cloud provider connections.                 |
|   5 | The integration divides responsibilities: OpenCost handles hardware pricing and cost aggregation, while LLMD provides LLM-specific operational metrics.       |
|   6 | Key metrics derived from the integration include dollars per token, hardware utilization, and cost-aware model routing capabilities.                          |
|   7 | The architecture uses Prometheus to bridge LLMD metrics with OpenCost, allowing for standardized cost exports via APIs or UI.                                 |
|   8 | Two cost attribution methodologies are supported: allocation costs (based on requested resources) and usage costs (based on actual consumption).              |
|   9 | Allocation costs are recommended for production environments to prevent over-provisioning, while usage costs are better for R&D to identify underutilization. |
|  10 | A live demo on an IBM Research cluster showed a model with $246 in allocation costs versus $22 in usage costs, indicating 90% idle time.                      |
|  11 | The OpenCost UI dashboard visualizes costs by model, namespace, and token type, highlighting significant cost differences between input and output tokens.    |
|  12 | Idle cost calculation is achieved by comparing shared and unshared API responses to isolate unused resources per model.                                       |
|  13 | The demo identified specific models with high idle rates, such as a model costing nearly $24,000 weekly while remaining mostly unused.                        |
|  14 | Future roadmap items include improving GPU allocation accuracy, supporting time slicing, and deepening GPU-specific metrics for better right-sizing.          |
|  15 | The team aims to empower financial decisions by analyzing GPU dimensions like PCIe saturation and NVLink investment worthiness.                               |

# Video

[![Video thumbnail](https://img.youtube.com/vi/v0qNmkJSJ8A/hqdefault.jpg)](https://www.youtube.com/watch?v=v0qNmkJSJ8A)

[Watch on YouTube](https://www.youtube.com/watch?v=v0qNmkJSJ8A)
