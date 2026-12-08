---
layout: default
title: "From Proxy to Platform: Building a Multi-Tenant AI Gateway - Dibyo Mukherjee & Tushar More, Adobe"
nav_order: 106
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "At KubeCon, Adobe’s central infrastructure team presented their experience building a multi-tenant AI gateway to consolidate fragmented model access across the company."
resource: "https://www.youtube.com/watch?v=YaEXW7f9Dr0"
youtube_stats:
  view_count: 0
  like_count: 2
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

At KubeCon, Adobe’s central infrastructure team presented their experience building a multi-tenant AI gateway to consolidate fragmented model access across the company.
Built on the LightLLM data plane, the platform introduced a self-service control plane console that allows teams to manage models, budgets, and routing rules independently, ensuring strict isolation of costs and logs between tenants.
The team detailed their evolution from supporting individual developers to handling complex agentic workloads, where they implemented robust attribution mechanisms to track spend for internal agents acting on behalf of employees and customer-facing agents.
To ensure platform reliability, Adobe established guarantees for seamless upgrades, scalable proxy performance based on in-flight metrics, and secure Kubernetes deployments using GitOps and network policies.
Looking ahead, the team is advancing multi-region support for data residency, piloting tenant-defined auto-routing configurations, and exploring the transition from API keys to workload identities for enhanced security and attribution.

# Main Points

|   # | Main point                                                                                                                                          |
| --: | --------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | Adobe built a central AI gateway on LightLLM to serve as a unified endpoint for model access across the company.                                    |
|   2 | The initial state involved teams using shared API keys or building isolated proxies, leading to poor cost attribution and security risks.           |
|   3 | The platform defines a tenant as a team rather than an individual, ensuring budgets, logs, and alerts are scoped to the team.                       |
|   4 | Multi-tenancy is achieved by isolating model deployments in separate cloud accounts with team-scoped keys to prevent cross-team access.             |
|   5 | A self-service console allows team admins to onboard models, define fallback rules, and manage budgets without platform team intervention.          |
|   6 | Internal agents that mint new keys frequently broke budget tracking, so the platform now stamps the acting human owner on every key.                |
|   7 | Customer-facing agents require trusted headers or token claims to identify the end customer, enabling per-customer budget enforcement.              |
|   8 | The platform guarantees reliable routing by enforcing tenant-defined fallback rules and scaling proxies based on in-flight request metrics.         |
|   9 | Upgrades follow a strict promotion path from dev to prod with a seven-day cooldown and API contract testing to prevent regressions.                 |
|  10 | Security patches bypass the cooldown period to ensure rapid deployment across the single managed gateway instance.                                  |
|  11 | Kubernetes infrastructure uses network policies, IAM roles for log access, and KEDA for scaling to maintain isolation and reliability.              |
|  12 | Future plans include multi-region deployment for data residency and piloting tenant-defined auto-routing with evaluation capabilities.              |
|  13 | Long-term strategy involves moving away from static API keys toward agent identity using Kubernetes service accounts and internal identity systems. |
|  14 | Open-weight models hosted in private clusters are treated as standard model providers within the gateway architecture.                              |

# Video

[![Video thumbnail](https://img.youtube.com/vi/YaEXW7f9Dr0/hqdefault.jpg)](https://www.youtube.com/watch?v=YaEXW7f9Dr0)

[Watch on YouTube](https://www.youtube.com/watch?v=YaEXW7f9Dr0)
