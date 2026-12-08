---
layout: default
title: "The Future of Kubernetes... Lucy Sweet, Anthropic, Ryan Hallisey, Nvidia & Filip Křepinský, Red Hat"
nav_order: 137
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "The Node Life Cycle Working Group is addressing gaps in Kubernetes node and pod disruption management through two primary initiatives: Specialized Life Cycle Management (SLM) and a new Eviction Req..."
resource: "https://www.youtube.com/watch?v=t8bC3AJ7coo"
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

The Node lifecycle Working Group is addressing gaps in Kubernetes node and pod disruption management through two primary initiatives: Specialized lifecycle Management (SLM) and a new Eviction Request API.
SLM introduces explicit node lifecycle conditions, such as "drain in progress," to improve interoperability between core components and user operators, while also tackling challenges related to coordinating multiple condition writers and controlling administrative intent to prevent conflicting actions like unintended reboots.
To solve the fragmentation and lack of observability in current pod termination mechanisms, the group has developed a declarative Eviction Request API that replaces the imperative, binary eviction endpoint with a system supporting prioritized responders, heartbeats, and progress tracking.
This new API allows for safer, more controlled evictions by enabling responders to handle complex tasks like migration or scaling before termination, with a fallback to traditional imperative eviction for compatibility.
The Eviction Request feature is scheduled for alpha release in Kubernetes 1.38 and is already being used in production by companies like Anthropic, with future plans to integrate it with ReplicaSets, Deployments, and other termination mechanisms to standardize disruption handling across the ecosystem.

# Main Points

|   # | Main point                                                                                                                                                |
| --: | --------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | The Node lifecycle Working Group aims to fill gaps in Kubernetes node and pod disruption by collaborating across multiple SIGs.                           |
|   2 | Specialized lifecycle Management (SLM) shares lifecycle states on core APIs to improve interoperability between core components and user operators.       |
|   3 | SLM addresses issues like DaemonSet rollouts failing due to nodes under maintenance by providing context to core controllers.                             |
|   4 | Node lifecycle conditions were merged as alpha in Kubernetes 1.37, allowing explicit expression of states like drain in progress.                         |
|   5 | A key challenge is coordinating condition writers, as multiple components can write conflicting values to node conditions.                                |
|   6 | The group is working on controlling intent to prevent automated controllers from taking conflicting actions, such as rebooting a node during maintenance. |
|   7 | Pod deletion preferences are being considered to allow influence over which pods are deleted, though the API is still in flux.                            |
|   8 | The current pod termination landscape is fragmented, leading to inconsistent behavior when pods are removed.                                              |
|   9 | API-initiated eviction is described as a point-and-shoot mechanism that is unobservable and lacks declarative intent.                                     |
|  10 | A new Eviction Request API is being developed to create a declarative, intent-based system for evictions.                                                 |
|  11 | Two new API resources support this: Eviction Request and Eviction, which manage the lifecycle and collaboration of eviction processes.                    |
|  12 | A new field called eviction responders on the Pod allows declarative specification of behaviors during eviction, including priority and domain.           |
|  13 | Multiple components can request eviction simultaneously, and the system progresses if at least one request is present.                                    |
|  14 | An Eviction Request Controller manages the process, creating a single Eviction object for responders to observe.                                          |
|  15 | Responders must fulfill a contract by providing heartbeats, progress reports, and expected completion times.                                              |
|  16 | If a responder fails or stops heartbeating, the system skips to the next responder or falls back to imperative eviction.                                  |
|  17 | The imperative eviction responder ensures compatibility with existing Pod Disruption Budgets (PDBs) and the legacy eviction API.                          |
|  18 | A live demo showed the Eviction Request API handling PDB violations with exponential backoff instead of bombarding the API.                               |
|  19 | The feature is scheduled for alpha release in Kubernetes 1.38, with follow-ups including ReplicaSet support and Deployment scaling.                       |
|  20 | Future work includes integrating preemption and kubectl drain with the new API, as well as supporting Pod Group APIs.                                     |
|  21 | Anthropic is using the Eviction Request API in production, having issued millions of requests, indicating strong industry adoption.                       |
|  22 | Future ideas include configurable heartbeat deadlines, cancellation policies, and unification of termination mechanisms.                                  |
|  23 | The working group meets every Monday at 8 a.m. Pacific Time and encourages community feedback via Kubernetes Slack.                                       |
|  24 | Standardizing node drain logic is a goal, as different tools like kubectl, Cluster Autoscaler, and Karpenter currently have varying definitions.          |

# Video

[![Video thumbnail](https://img.youtube.com/vi/t8bC3AJ7coo/hqdefault.jpg)](https://www.youtube.com/watch?v=t8bC3AJ7coo)

[Watch on YouTube](https://www.youtube.com/watch?v=t8bC3AJ7coo)
