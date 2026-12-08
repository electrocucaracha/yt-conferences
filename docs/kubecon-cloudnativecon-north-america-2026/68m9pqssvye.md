---
layout: default
title: "Seeing Inside LLM Inference: Observability and Cost... Nili Guy, IBM & Guangya Liu, JPMorgan Chase"
nav_order: 15
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: Guan Liu from JP Morgan and Nini Guy from IBM Research presented an overview of observability and cost management in the LLM Inference Distribution (LLMD) project.
resource: "https://www.youtube.com/watch?v=68m9PQsSvyE"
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

Guan Liu from JP Morgan and Nini Guy from IBM Research presented an overview of observability and cost management in the LLM Inference Distribution (LLMD) project.
Liu detailed the architecture’s key features, including end-cache-aware routing and the separation of prefill and decode phases to prevent blocking, which necessitates robust end-to-end tracing.
He demonstrated how correlating metrics, traces, and logs allows engineers to diagnose issues, such as a slow time-to-first-token caused by a misconfigured weight that prevented requests from utilizing cached data.
Nini Guy then explained how this observability data is leveraged to calculate granular costs, distinguishing between allocation and usage costs per tenant and token.
By integrating LLMD metrics with the Open Cost project, the team can analyze hardware utilization and compare the economic viability of self-hosted models against external providers, with all contributions remaining upstream in the open-source community.

# Main Points

|   # | Main point                                                                                                                                   |
| --: | -------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | RMD uses a smart router for end-cache aware routing to send requests to ports with existing caches, avoiding recomputation.                  |
|   2 | Prefill and decode operations run on different parts of the system to prevent blocking each other.                                           |
|   3 | A request flows through Envoy, EPP, KV cache checks, prefill, and decode components, necessitating end-to-end observability.                 |
|   4 | End-to-end tracing visualizes the request path across components like EPP, KV cache, and schedulers using color-coded traces.                |
|   5 | Key trace attributes include the longest cached prefix, top endpoints, scores, time to first token, and queue latency.                       |
|   6 | Correlation between metrics, traces, and logs is supported, allowing users to jump from Grafana metrics to Jaeger traces.                    |
|   7 | Log and trace correlation is achieved by grepping trace IDs in logs, as direct dashboard support is not yet available.                       |
|   8 | A demo demonstrated diagnosing slow time to first token by correlating P99 alerts with traces to identify routing issues.                    |
|   9 | The root cause of high latency was a bad configuration setting a cache weight to zero, causing the request to bypass the cached pod.         |
|  10 | Comparing good and bad traces showed that correct weighting allows cached pods to win, reducing prefill time from 569ms to 152ms.            |
|  11 | Observability metrics from LLMd enable tracking of request flow, pod selection, token caching, and generation for cost analysis.             |
|  12 | Cost tracking is critical for organizations comparing self-hosted open-weight models against external providers like Claude or ChatGPT.      |
|  13 | Costs are categorized into allocation costs based on hardware type and usage costs per tenant or user.                                       |
|  14 | Per-token cost is calculated by dividing total serving costs by the amount of tokens served, providing granular insights.                    |
|  15 | The system integrates LLMd observability metrics with Open Cost, a CNCF project, to calculate infrastructure and serving costs.              |
|  16 | Metrics from Prometheus, including VLLM and SGLang data, are combined with Open Cost to model costs per token and hardware utilization.      |
|  17 | This integration helps identify idle hardware and optimize resource usage by analyzing cost per model, workload, and tenant.                 |
|  18 | All contributions, including Grafana dashboards and Open Cost integrations, are upstream in LLMd, and community participation is encouraged. |

# Video

[![Video thumbnail](https://img.youtube.com/vi/68m9PQsSvyE/hqdefault.jpg)](https://www.youtube.com/watch?v=68m9PQsSvyE)

[Watch on YouTube](https://www.youtube.com/watch?v=68m9PQsSvyE)
