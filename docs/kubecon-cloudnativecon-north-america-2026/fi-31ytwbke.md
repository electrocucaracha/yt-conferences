---
layout: default
title: "Simplifying Distributed LLM Serving: What's New in KServe - Gavrish Prabhu, Nutanix"
nav_order: 280
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Gaurish Prabhu, a KServe maintainer and technical manager at Nutanix, presents KServe as a platform designed to manage the lifecycle of model serving on Kubernetes, particularly for Large Language ..."
resource: "https://www.youtube.com/watch?v=FI-31YtwBKE"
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

Gaurish Prabhu, a KServe maintainer and technical manager at Nutanix, presents KServe as a platform designed to manage the lifecycle of model serving on Kubernetes, particularly for Large Language Models (LLMs).
While the traditional Inference Service CRD was effective for Predict AI, it lacks the complexity required for production-grade LLM deployments, which necessitate features like routing, proxies, and KV cache management.
To address this, KServe has introduced a new LLM Inference Service CRD specifically tailored for generative AI, which supports advanced configurations such as multi-node setups, prefill-decode pods, data and expert parallelism, and gateway configurations.
This new CRD is structured around three main components: the model, the router for scheduling and gateways, and templates for worker deployment.
Prabhu concludes by inviting the community to engage with the KServe working group, which meets biweekly on Thursdays, and to participate in upcoming maintenance sessions and booth activities to share strategies for deploying the latest AI models.

# Main Points

|   # | Main point                                                                                           |
| --: | ---------------------------------------------------------------------------------------------------- |
|   1 | The speaker, Gaurish Prabhu, is a KServe maintainer and technical manager at Nutanix.                |
|   2 | KServe originated from the KFlow project's Predict UI and has evolved to support LLMs.               |
|   3 | Managing the lifecycle of model serving requires more than just running VLLM pods in production.     |
|   4 | Production LLM systems need routers, proxies, and KV cache management.                               |
|   5 | The traditional inference service CRD is battle-tested but not designed for generative AI use cases. |
|   6 | A new LLM inference service CRD was created specifically for generative AI workloads.                |
|   7 | The LLM inference service CRD manages single-node and multi-node deployments.                        |
|   8 | It supports prefill and decode pods, data parallelism, and expert parallelism.                       |
|   9 | The CRD handles KV cache managers, transfers, routing, and gateway configurations.                   |
|  10 | Unlike the simpler Predict AI inference service, the LLM version has three main components.          |
|  11 | The first component is the model component, similar to the standard inference service.               |
|  12 | The second component is the router, handling routing, gateways, and schedulers.                      |
|  13 | The third component is the template, managing worker prefill and deployment runtime items.           |
|  14 | KServe aims to be the platform for simplifying AI model deployment on Kubernetes.                    |
|  15 | The project welcomes community contributions to share strategies for deploying latest models.        |
|  16 | The KServe working group meets biweekly on Thursdays at 9:00 AM PST.                                 |
|  17 | Contributor channels are available on Slack for community engagement.                                |
|  18 | A deep dive maintenance session is scheduled for the next day at 2:50 PM.                            |
|  19 | A KServe booth is available in the project pavilion on half-day basis.                               |
|  20 | The booth is open on Tuesday, Wednesday, and Thursday.                                               |

# Video

[![Video thumbnail](https://img.youtube.com/vi/FI-31YtwBKE/hqdefault.jpg)](https://www.youtube.com/watch?v=FI-31YtwBKE)

[Watch on YouTube](https://www.youtube.com/watch?v=FI-31YtwBKE)
