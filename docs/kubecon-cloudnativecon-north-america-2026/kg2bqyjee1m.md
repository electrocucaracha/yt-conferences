---
layout: default
title: "Autoscaling at Scale with KEDA - Ali Aqel, Stripe"
nav_order: 334
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Ali, an engineer at Stripe and core contributor to KEDA, presented a talk at CubeCon on implementing autoscaling at scale using Kubernetes Event-Driven Autoscaling (KEDA)."
resource: "https://www.youtube.com/watch?v=Kg2BqYjEe1M"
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

Ali, an engineer at Stripe and core contributor to KEDA, presented a talk at CubeCon on implementing autoscaling at scale using Kubernetes Event-Driven Autoscaling (KEDA).
He outlined four core principles for managing autoscaling in large organizations: safety, stability, scalability, and simplicity.
To ensure safety, Stripe implements rollout protections, guardrails against scaling to zero for critical services, and "break glass" tooling that allows operators to pause scaling or force activation during incidents.
Stability is maintained through comprehensive canary testing for every scaler type, rigorous alerting, and circuit breakers that automatically lock scale-downs if mass degradation is detected.
For scalability, the team tunes Kubernetes controller managers, optimizes caching and polling intervals based on workload criticality, and dedicates specific Prometheus workspaces to autoscaling to avoid rate limits.
Finally, simplicity is achieved by abstracting complex Kubernetes primitives into user-friendly templates and internal developer portal UIs, allowing product engineers to manage autoscaling without needing deep knowledge of Kubernetes objects or YAML configurations.

# Main Points

|   # | Main point                                                                                                                                                                |
| --: | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | The speaker is an engineer at Stripe's Kubernetes team and a core contributor to the Keda project.                                                                        |
|   2 | Stripe operates a large global infrastructure with over 90 self-managed Kubernetes clusters across six regions.                                                           |
|   3 | The fleet hosts approximately 84,000 deployments and 180,000 application pods supporting over 8,600 services.                                                             |
|   4 | Autoscaling at Stripe must adhere to four core principles: safety, stability, scalability, and simplicity.                                                                |
|   5 | Upstream Keda and HPA were insufficient for Stripe's needs due to poor rollout safety, limited incident mitigation, and default configurations suited for small clusters. |
|   6 | Safety is ensured by protecting rollouts so that new traffic targets match the scale of existing targets.                                                                 |
|   7 | Guardrails prevent most services from scaling to zero and require a minimum of three replicas for high-criticality services to ensure availability zone spread.           |
|   8 | A pod deletion cost controller was built to preserve availability zone distribution during scale-down events.                                                             |
|   9 | Break-glass tooling includes annotations to pause autoscaling or lock scale-downs during incidents.                                                                       |
|  10 | Operators can use command-line tools to manually scale up specific services or entire cohorts if autoscaling is degraded.                                                 |
|  11 | A force activation annotation was upstreamed to Keda to quickly activate services scaled to zero during metric source outages.                                            |
|  12 | Stability is maintained through canary deployments for every supported scaler type to verify expected scaling behavior.                                                   |
|  13 | Alerts and pages are triggered when canaries detect degradation, API server issues, or mass scale-down events.                                                            |
|  14 | Scalability is achieved by tuning the kube-controller-manager and Keda concurrency settings.                                                                              |
|  15 | Polling intervals and caching policies are adjusted based on workload criticality to optimize performance.                                                                |
|  16 | Dedicated Prometheus workspaces are used for autoscaling to avoid rate limits and protect monitoring alerts.                                                              |
|  17 | Custom external scalers, such as for Temporal, are built to integrate with internal circuit breaker systems.                                                              |
|  18 | Simplicity is prioritized by abstracting Kubernetes primitives behind templates and an internal developer portal UI.                                                      |
|  19 | Product engineers configure autoscaling via simple parameters without needing knowledge of Kubernetes objects or YAML.                                                    |
|  20 | In a scaler outage, platform teams can activate all affected workers to allow scaling on alternative metrics like CPU.                                                    |
|  21 | During capacity outages, scale-downs are locked, and failover regions are pre-scaled to maintain service availability.                                                    |
|  22 | Cluster priority tiers determine the scale loop speed, with higher-tier clusters offering faster scaling for critical APIs.                                               |
|  23 | Canary agents run every five minutes in each cluster to test specific scaler types using dedicated deployments.                                                           |
|  24 | Stripe does not currently use scale jobs but relies on scaled objects for workloads like Temporal workers.                                                                |

# Video

[![Video thumbnail](https://img.youtube.com/vi/Kg2BqYjEe1M/hqdefault.jpg)](https://www.youtube.com/watch?v=Kg2BqYjEe1M)

[Watch on YouTube](https://www.youtube.com/watch?v=Kg2BqYjEe1M)
