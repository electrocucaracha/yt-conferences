---
layout: default
title: "Allocating Kubernetes Idle Per-Instance — Letting Scale Do What... Vinicius Krischke, Nubank"
nav_order: 58
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Vinicius from Nubank discusses a more effective method for allocating Kubernetes idle costs by analyzing resources on a node-by-node basis rather than distributing total idle costs proportionally b..."
resource: "https://www.youtube.com/watch?v=irOKiJGE_-4"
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

Vinicius from Nubank discusses a more effective method for allocating Kubernetes idle costs by analyzing resources on a node-by-node basis rather than distributing total idle costs proportionally based on request volume.
He argues that the traditional approach is flawed because a service’s share of requests does not necessarily correlate with the idle capacity it generates.
By allocating costs directly to the nodes where resources reside, the system accurately signals the true cost of inefficient configurations, such as services with high memory but low CPU usage, thereby aligning engineering incentives with actual resource consumption.
While acknowledging that this method might occasionally assign idle costs to services that did not cause them, Vinicius explains that as the environment scales, these anomalies average out, resulting in a robust and self-correcting cost signal.
This approach eliminates the need for complex manual rules, allowing engineers to make informed decisions based on a clear understanding of the real costs associated with running their workloads.

# Main Points

|   # | Main point                                                                                                                                |
| --: | ----------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | The speaker, Vinicius from Nubank, discusses methods for allocating Kubernetes idle costs.                                                |
|   2 | Traditional allocation spreads total monthly idle costs across workloads based on their percentage of total requests.                     |
|   3 | This traditional method is flawed because a resource's share of requests does not necessarily correlate with its share of generated idle. |
|   4 | Nubank adopted a node-by-node allocation strategy to assign idle costs to the specific resources running on those nodes.                  |
|   5 | This approach shifts costs to the resources that actually generate idle, creating a direct cost signal for engineers.                     |
|   6 | Engineers who create inefficient services, such as those with high memory but low CPU, receive the associated cost signals.               |
|   7 | The goal is to align incentives so engineers understand the true cost of running each node and pod.                                       |
|   8 | Engineers can then make informed decisions about whether the cost of their resource configuration is justified.                           |
|   9 | While a service might randomly fail on a node with high idle, the probability of this recurring is low.                                   |
|  10 | As the environment scales with more instances, the allocation approach converges toward the statistical mean.                             |
|  11 | This method avoids the need for complex, manually defined allocation rules.                                                               |
|  12 | Setting up allocation at a lower level allows the system to self-correct and deliver accurate cost signals.                               |
|  13 | The primary benefit is enabling engineers to make actual decisions based on transparent cost data.                                        |

# Video

[![Video thumbnail](https://img.youtube.com/vi/irOKiJGE_-4/hqdefault.jpg)](https://www.youtube.com/watch?v=irOKiJGE_-4)

[Watch on YouTube](https://www.youtube.com/watch?v=irOKiJGE_-4)
