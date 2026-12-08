---
layout: default
title: "Why Are You Still Wasting Whole GPUs? Hardware-Level Sharing, Scheduled with... Engin Diri, Pulumi"
nav_order: 237
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "At KubeCon, a Solutions Architect from Pulumi shared insights on optimizing GPU utilization for AI workloads, addressing the inefficiency of dedicating entire GPUs to single tasks."
resource: "https://www.youtube.com/watch?v=qGvckRV9AwU"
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

At KubeCon, a Solutions Architect from Pulumi shared insights on optimizing GPU utilization for AI workloads, addressing the inefficiency of dedicating entire GPUs to single tasks.
The speaker outlined the evolution from basic Kubernetes device plugins and time-slicing, which suffer from poor utilization or lack of fault isolation, to leveraging NVIDIA Multi-Instance GPU (MIG) technology for dedicated memory and cache isolation.
A key focus was the adoption of Dynamic Resource Allocation (DRA) in Kubernetes 1.34, which allows for granular, attribute-based GPU scheduling similar to persistent volume claims, enabling platform engineers to create efficient "golden path" service offerings.
The presentation included a live demonstration of deploying models like Llama 3 using DRA and an inference gateway for intelligent load balancing, highlighting the benefits of open-source CNCF tools in European enterprise environments.
Finally, the speaker discussed ongoing challenges such as quota management, scaling large models across nodes using leader-worker sets, and the importance of implementing policy-as-code guardrails to ensure secure and cost-effective GPU operations.

# Main Points

|   # | Main point                                                                                                                                              |
| --: | ------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | The speaker, a Solutions Architect at Pulumi, shares experiences from KubeCon regarding the shift from standard microservices to AI workloads.          |
|   2 | European enterprises, such as BMW, Volkswagen, and Continental, are increasingly building internal AI platforms using Kubernetes and open-source tools. |
|   3 | Revolut switched to self-hosting the GLM 3.5 model to reduce costs, lower lead times, and comply with European regulations.                             |
|   4 | Initial GPU management strategies included using Kubernetes device plugins for whole GPUs or time slicing, both of which had significant drawbacks.     |
|   5 | Whole GPU allocation leads to low utilization and wasted costs, while time slicing lacks memory and fault isolation, creating noisy neighbor risks.     |
|   6 | Multi-Instance GPU (MIG) technology was adopted to provide dedicated memory, cache, and fault isolation between workloads on a single card.             |
|   7 | Dynamic Resource Allocation (DRA), introduced in Kubernetes 1.34, allows for granular resource requests using attributes rather than simple integers.   |
|   8 | DRA utilizes familiar patterns like Device Classes and Resource Claims, similar to Persistent Volume Claims, to manage GPU slices.                      |
|   9 | The NVIDIA DRA driver automatically publishes resource slices and profiles to the cluster, enabling precise scheduling of workloads.                    |
|  10 | An inference gateway aligned with the Gateway API was implemented to enable intelligent load balancing based on target system busyness.                 |
|  11 | A live demo demonstrated deploying a node with an RTX GPU, verifying MIG profiles, and serving a model via an OpenAI-compatible endpoint.               |
|  12 | Operational challenges for day-two operations include managing MIG quotas, admission policies, and evaluating Kubernetes 1.37 features.                 |
|  13 | Handling large language models that exceed single-node capacity involves evaluating Leader-Worker Sets and layering strategies across nodes.            |
|  14 | Key takeaways include using MIG for multi-tenant isolation, considering time slicing for trusted bursty jobs, and implementing strict guardrails.       |
|  15 | Best practices for rollout involve labeling node pools with MIG configs, naming slices properly, and managing race conditions between DRA and MIG.      |
|  16 | Cost management requires implementing billing mechanisms to charge back teams based on slice usage hours.                                               |
|  17 | Policy-as-code tools like Pulumi and Kyverno are recommended to enforce guardrails and provide shift-left feedback before cluster deployment.           |

# Video

[![Video thumbnail](https://img.youtube.com/vi/qGvckRV9AwU/hqdefault.jpg)](https://www.youtube.com/watch?v=qGvckRV9AwU)

[Watch on YouTube](https://www.youtube.com/watch?v=qGvckRV9AwU)
