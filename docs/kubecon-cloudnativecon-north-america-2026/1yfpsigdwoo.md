---
layout: default
title: "From Maintenance Chaos to Steady Uptime:... Natalie Bandel & Soumya Balakrishnan, NVIDIA"
nav_order: 341
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Natalie and Somia from NVIDIA presented a solution for coordinating Kubernetes cluster maintenance across a global fleet of GPU clusters, addressing the challenge of balancing software upgrades wit..."
resource: "https://www.youtube.com/watch?v=1YFPSigDwOo"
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

Natalie and Somia from NVIDIA presented a solution for coordinating Kubernetes cluster maintenance across a global fleet of GPU clusters, addressing the challenge of balancing software upgrades with the need to preserve active gaming sessions.
Their system applies GitOps principles to node maintenance by declaring target versions in Git, which a new drift-detecting controller compares against the actual kubelet versions running on nodes to identify discrepancies.
When drift is detected, the controller requests maintenance from a fleet rollout planner, which orchestrates the work across the entire fleet while ensuring no conflicts occur through a cluster lock service that acts as a gatekeeper for permissions.
This approach replaces manual coordination via spreadsheets and chat requests with an automated, declarative workflow where the fleet planner tracks progress and the in-cluster drain coordinator determines the optimal order for node maintenance based on local capacity and health.
The speakers highlighted that this architecture leverages existing Kubernetes patterns and upcoming upstream features, such as eviction requests and node lifecycle conditions, to provide a robust, scalable framework for fleet-wide maintenance that minimizes downtime and eliminates the need for human intervention in routine upgrade scheduling.

# Main Points

|   # | Main point                                                                                                                                            |
| --: | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | The speakers from NVIDIA presented a fleet-level maintenance system for Kubernetes GPU clusters to balance software upgrades with workload uptime.    |
|   2 | The core challenge is coordinating maintenance across multiple data centers without terminating active gaming sessions or causing expensive downtime. |
|   3 | The solution applies GitOps principles to node maintenance, using Git as the single source of truth for desired software versions.                    |
|   4 | A new drift detecting controller runs in each cluster to compare the desired version in Git against the actual kubelet version on nodes.              |
|   5 | This controller identifies nodes that are downrev and raises maintenance requests to a central fleet rollout planner.                                 |
|   6 | Nodes that are ahead of the target version or explicitly excluded from maintenance are ignored by the drift detection logic.                          |
|   7 | The fleet rollout planner orchestrates maintenance across the entire fleet and tracks progress for each cluster.                                      |
|   8 | A cluster lock service acts as a gatekeeper to prevent conflicting maintenance, incidents, or change freezes from overlapping.                        |
|   9 | If a lock is denied, the maintenance request waits and retries later rather than failing, ensuring the upgrade eventually completes.                  |
|  10 | An in-cluster drain coordinator determines the order and number of nodes to drain based on capacity and health.                                       |
|  11 | The system replaces manual coordination via Slack, spreadsheets, or asking colleagues for status updates with automated tracking.                     |
|  12 | A node is considered fully done only when it is upgraded, validated, and returned to service; failed nodes remain cordoned.                           |
|  13 | The architecture ensures idempotency, so requesting the same maintenance multiple times results in only one execution.                                |
|  14 | Upstream Kubernetes is developing capabilities like eviction requests and node lifecycle conditions to support these patterns.                        |
|  15 | The team chose not to use Kapp because they needed fleet-wide orchestration, whereas Kapp operates per cluster.                                       |
|  16 | The current implementation supports Kubernetes version upgrades, with plans to extend it to GPU driver updates.                                       |
|  17 | The system relies on node objects reporting their versions, allowing the controller to detect drift via API calls.                                    |
|  18 | This approach allows operators to declare a target version once and have the entire fleet reconcile to that state automatically.                      |

# Video

[![Video thumbnail](https://img.youtube.com/vi/1YFPSigDwOo/hqdefault.jpg)](https://www.youtube.com/watch?v=1YFPSigDwOo)

[Watch on YouTube](https://www.youtube.com/watch?v=1YFPSigDwOo)
