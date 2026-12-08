---
layout: default
title: "DisaggregatedSet Meets Multi-EPP:... Mathis Felardos & Lucas Fernandes Martins, Mistral AI"
nav_order: 82
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Mathis Valardos and Lucas from Mistral AI presented their open-source contributions to the LLM Inference Engine (LLMD), focusing on disaggregated serving and horizontal scaling."
resource: "https://www.youtube.com/watch?v=pVKqTxIDZcw"
youtube_stats:
  view_count: 0
  like_count: 1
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

Mathis Valardos and Lucas from Mistral AI presented their open-source contributions to the LLM Inference Engine (LLMD), focusing on disaggregated serving and horizontal scaling.
Mathis introduced "disaggregated sets," a feature integrated into the Leader Worker Set project that physically separates the compute-bound prefill and memory-bound decode phases of LLM inference to improve performance and quality of service.
This solution addresses the operational complexity of disaggregated serving by providing declarative Kubernetes configurations for topology-aware placement, coordinated rollouts, and cross-revision gating to ensure safe updates without production incidents.
Lucas then detailed the implementation of multi-EPP (Endpoint Picker) active-active mode, which solves the limitations of the default active-passive setup by allowing multiple EPP replicas to serve traffic simultaneously.
To prevent state divergence among these replicas, they introduced a cross-replica syncer interface with a concrete Redis-based implementation that aggregates in-flight load data, enabling the system to scale horizontally and sustain higher request rates without the downtime or suboptimal routing associated with leader lease transfers.

# Main Points

|   # | Main point                                                                                                                                     |
| --: | ---------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | Mistral is a European frontier lab that trains and serves open-source LLMs, requiring efficient inference at scale.                            |
|   2 | The team contributed two main features to the LLM Inference Gateway (LLMD): Disaggregated Sets and Multi-EPP.                                  |
|   3 | Disaggregated serving splits LLM inference into compute-bound prefill and memory-bound decode phases to improve performance.                   |
|   4 | Disaggregated serving is complex to manage due to KV cache transfer issues, incompatible peers, and coordinated rollout requirements.          |
|   5 | Disaggregated Sets is a contribution to the Leader Worker Set project, treating prefill and decode groups as single units for deployment.      |
|   6 | The system supports topology-aware placement, independent walls, and coordinated updates via declarative Kubernetes configuration.             |
|   7 | A progressive window mechanism shifts traffic gradually to maintain the prefill-to-decode ratio during rollouts.                               |
|   8 | Independent auto-scaling allows safe scaling up or down during rollouts without custom CRDs.                                                   |
|   9 | Cross-revision gating ensures compatibility between prefill and decode revisions to prevent production incidents during updates.               |
|  10 | Disaggregated Sets is integrated into LLMD v1 and supports multiple phases, including encode for image processing.                             |
|  11 | LLMD defaults to active-passive mode for External Processors (EPP), causing downtime or suboptimal routing during failovers.                   |
|  12 | Active-passive mode limits horizontal scaling, forcing vertical scaling of a single EPP to handle increased traffic.                           |
|  13 | Multiple EPPs serving traffic independently fall out of sync, resulting in divergent views of in-flight load and tokens.                       |
|  14 | A Cross-Replica Syncer interface was introduced to abstract state synchronization, allowing custom implementations like Redis or peer-to-peer. |
|  15 | The Cross-Replica Contributor interface simplifies plugin onboarding by requiring only set/get functions and an aggregate function.            |
|  16 | The Redis syncer implementation uses a background goroutine to update shared state every 50 milliseconds, avoiding hot-path round trips.       |
|  17 | Local atomic values are aggregated with remote Redis state to provide accurate load information for routing decisions.                         |
|  18 | Experiments show that three EPPs using Redis syncer sustain the same cache hit rates as a single active EPP.                                   |
|  19 | Over 90% of measurements show zero discrepancy between Redis state and local values at 200 to 800 requests per second.                         |
|  20 | Horizontal scaling with three EPPs sustains higher traffic loads compared to a single EPP, which breaks down around 700 RPS.                   |
|  21 | CPU utilization per replica is lower with multiple EPPs because each handles only a fraction of the total traffic.                             |
|  22 | Community contributions include Set Batch to reduce Redis transactions and a peer-to-peer syncer to eliminate Redis dependency.                |

# Video

[![Video thumbnail](https://img.youtube.com/vi/pVKqTxIDZcw/hqdefault.jpg)](https://www.youtube.com/watch?v=pVKqTxIDZcw)

[Watch on YouTube](https://www.youtube.com/watch?v=pVKqTxIDZcw)
