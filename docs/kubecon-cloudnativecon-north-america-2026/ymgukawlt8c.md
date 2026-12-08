---
layout: default
title: "Who Ran Up the Inference Bill? AI Traffic Control with KServe and... Lasse Vierow, Independent"
nav_order: 228
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "This KubeCon presentation by independent cloud engineer Lasse addresses the challenge of tracking and controlling AI inference costs, which often explode due to variable token usage and complex rou..."
resource: "https://www.youtube.com/watch?v=ymgukAwlT8c"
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

This KubeCon presentation by independent cloud engineer Lasse addresses the challenge of tracking and controlling AI inference costs, which often explode due to variable token usage and complex routing requirements.
The speaker explains that traditional Kubernetes load balancing methods, such as round-robin, are inefficient for AI workloads because they ignore critical factors like KV cache states and request duration, leading to higher expenses.
To solve this, the talk introduces a solution combining KServe for model serving and the Gateway API inference extension for intelligent traffic management, which routes requests based on cache efficiency and specific model attributes.
A live demo using a local Kind cluster and Agent Gateway illustrates how to implement token-level visibility, enforce team-specific budget limits, apply guardrails to block sensitive data, and configure automatic failover to cloud-based LLMs during outages.
The session concludes by emphasizing the importance of attributing costs to specific teams through token metrics rather than simple request counts, ensuring that organizations can manage spend effectively while maintaining high availability and security standards.

# Main Points

|   # | Main point                                                                                                                                                            |
| --: | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | The session addresses the problem of uncontrolled AI inference costs and the lack of visibility into which teams or services consume tokens.                          |
|   2 | Traditional request-based metrics are insufficient for AI workloads because token consumption varies drastically per request, ranging from tens to tens of thousands. |
|   3 | Inference traffic differs from classic traffic in duration, cost, routing logic, and backend requirements, making standard load balancing ineffective.                |
|   4 | KServe simplifies local model deployment by managing HTTP routes, inference pools, and endpoint pickers through a single resource definition.                         |
|   5 | Gateway API acts as a front door for all internal and external traffic, enabling centralized control over model access.                                               |
|   6 | The inference extension enhances routing by using endpoint pickers that consider KV cache, prefixes, and low-rank adapters for efficient pod selection.               |
|   7 | Agent Gateway is used as an AI-aware gateway to implement token-level tracking, budget limits, and guardrails.                                                        |
|   8 | Local model costs can be estimated by dividing GPU hours by token count to visualize spending per token.                                                              |
|   9 | Budget limits allow specific teams, such as ML research, to be restricted to a set token allowance without affecting other teams.                                     |
|  10 | Failover scenarios enable automatic switching to cloud-based large language models if local models reach limits or go down.                                           |
|  11 | Guardrails at the gateway level block sensitive data, such as credit card numbers, from reaching the model, preventing unnecessary token costs.                       |
|  12 | A live demo using a Kind cluster, Agent Gateway, and KServe demonstrated splitting bills by team based on actual token usage.                                         |
|  13 | Standard Gateway API logs show only status codes, while inference extension logs provide detailed input and output token counts.                                      |
|  14 | The ML research team consumed the most tokens despite having fewer requests than other teams, highlighting the need for token-based accounting.                       |
|  15 | When the ML research team exceeded its 60,000-token limit, it received 429 errors, while other teams continued to receive 200 responses.                              |
|  16 | The failover test showed that when the local mock LLM failed with a 500 error, the cloud LLM instantly took over to maintain service continuity.                      |
|  17 | Key takeaways include tracking tokens rather than requests, controlling spend at the gateway, and building on standard APIs.                                          |
|  18 | Resources for further exploration include the KServe CNCF Slack channel, Agent Gateway Discord, and documentation on both official sites.                             |

# Video

[![Video thumbnail](https://img.youtube.com/vi/ymgukAwlT8c/hqdefault.jpg)](https://www.youtube.com/watch?v=ymgukAwlT8c)

[Watch on YouTube](https://www.youtube.com/watch?v=ymgukAwlT8c)
