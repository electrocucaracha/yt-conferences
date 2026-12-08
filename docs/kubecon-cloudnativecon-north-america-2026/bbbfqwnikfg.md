---
layout: default
title: "The New Scaling Matrix: Balancing In-Place Resizing, VPA, HPA and... Dolis Sharma, Solo.io"
nav_order: 183
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "The speaker, a CNCF ambassador, outlines the evolution of Kubernetes resource optimization, contrasting legacy methods like HPA, VPA, and label-based cleanup with emerging agentic workload requirem..."
resource: "https://www.youtube.com/watch?v=BbbfqWnikfg"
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

The speaker, a CNCF ambassador, outlines the evolution of Kubernetes resource optimization, contrasting legacy methods like HPA, VPA, and label-based cleanup with emerging agentic workload requirements.
He argues that traditional tools often conflict with GitOps workflows and fail to address the unique idle-state behavior of AI agents, which consume resources while waiting for human or LLM input.
To solve this, he proposes an opt-in right-sizing service that uses Kyverno policies and VPA recommendations to generate actionable insights, allowing developers to choose between automated pull requests, in-place resizing, or manual intervention.
For agentic workloads, he introduces Agent Substrate, a runtime that decouples agent state from infrastructure by snapshotting idle sessions, thereby preventing API overload and resource waste associated with one-agent-per-pod models.
The presentation concludes with a recommendation to pilot these new agentic solutions carefully, as they are still maturing compared to established legacy practices.

# Main Points

|   # | Main point                                                                                                                                                                                      |
| --: | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | The speaker, Tulus, a CNCF ambassador, discusses the evolution of resource optimization from legacy applications to agentic workloads.                                                          |
|   2 | Legacy solutions like HPA, VPA, and Karpenter work for traditional apps but face pitfalls such as conflicts between HPA and VPA and GitOps disruption.                                          |
|   3 | VPA should be kept in recommender mode to avoid breaking GitOps workflows and creating conflicts with CD pipelines.                                                                             |
|   4 | In-place pod resizing is beneficial for JVM applications to optimize CPU after startup but requires restarts for memory changes and can disrupt GitOps if applied broadly.                      |
|   5 | A flexible right-sizing solution allows developers to choose actions like creating PRs, auto-merging, in-place updates, or receiving alerts based on application labels.                        |
|   6 | The proposed architecture uses Kyverno policies to generate VPA recommendations and compare them with deployed resources, creating policy reports for over or under-provisioning.               |
|   7 | An agent in the hub cluster can analyze these policy reports and GitHub repositories to create rightsized YAMLs, submitting PRs for human review to ensure safety.                              |
|   8 | Usage-aware cleanup replaces label-based TTLs by analyzing OTel traces and Prometheus metrics to identify unused resources, adding labels for scheduled deletion rather than immediate removal. |
|   9 | Agentic workloads differ from applications because agents are often idle while waiting for human or LLM input, leading to inefficient resource usage in one-agent-per-pod models.               |
|  10 | Traditional Kubernetes scaling causes API overload and state loss when scaling agent sessions, as pod restarts take time and volume attachment is complex.                                      |
|  11 | Agent Substrate is an open-source runtime that segregates application logic (actors) from infrastructure (workers) to optimize resource usage for agents.                                       |
|  12 | Agent Substrate uses snapshotting to preserve agent state during idle periods, allowing sessions to be unsubscribed from workers and resumed later without data loss.                           |
|  13 | This approach enables thousands of agent sessions to run on a small number of nodes by only allocating resources to active sessions.                                                            |
|  14 | Agent Substrate is currently GA but new, so the speaker recommends starting with a proof of concept rather than deploying directly to production.                                               |

# Video

[![Video thumbnail](https://img.youtube.com/vi/BbbfqWnikfg/hqdefault.jpg)](https://www.youtube.com/watch?v=BbbfqWnikfg)

[Watch on YouTube](https://www.youtube.com/watch?v=BbbfqWnikfg)
