---
layout: default
title: "Kubernetes with Conviction: How Customization is... Jago Macleod, Google & Shaun Hopper, Meta"
nav_order: 371
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Jago McLeod, who leads Kubernetes at Google, explains that while GKE achieves five nines of reliability through careful release channels, its largest customers require faster customization and lowe..."
resource: "https://www.youtube.com/watch?v=00CqTnLQTF0"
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

Jago McLeod, who leads Kubernetes at Google, explains that while GKE achieves five nines of reliability through careful release channels, its largest customers require faster customization and lower-level control than standard Kubernetes provides.
To address this, Google has redefined Kubernetes as a kernel or library, enabling the creation of specialized, workload-optimized runtimes through a process called GKE Frontier.
This operational model allows for surgical patches and rapid integration of upstream features, compressing development timelines from months to days by avoiding perpetual forks.
Sean Hopper from Meta highlights how GKE Frontier facilitated critical customizations, such as using a custom Ubuntu image and implementing a "GKE upgrade excluded" tag to protect running workloads during node pool updates.
Additionally, Meta was able to modify daemon set update strategies, such as setting them to "on delete," to better control rollouts across their extensive infrastructure.

# Main Points

|   # | Main point                                                                                                                                                               |
| --: | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
|   1 | Jago McLeod leads Kubernetes at Google and discusses the evolution of Kubernetes with Sean Hopper from Meta.                                                             |
|   2 | GKE utilizes a complex system of release channels including rapid, regular, stable, and extended options to ensure reliability.                                          |
|   3 | Customers often exercise extreme caution by rolling out changes one cluster at a time and using upstream canary clusters to prevent workload breakage.                   |
|   4 | GKE has achieved five nines of reliability for auto upgrades, a milestone reached through years of incremental improvements.                                             |
|   5 | Large customers require faster delivery speeds, deep customization, and the ability to swap out components like schedulers and auto scalers.                             |
|   6 | These customers operate clusters with hundreds of thousands of nodes and specialized API servers, requiring low-level tuning of operating systems and kernel parameters. |
|   7 | The goal is to reduce implementation time from weeks or months to hours or days for critical feature backports and customizations.                                       |
|   8 | Kubernetes is now conceptualized as a kernel or library from which specific components can be extracted to create specialized, workload-optimized runtimes.              |
|   9 | The GKE Frontier operational model uses a base from the regular release channel that has accumulated soak time and had bugs patched.                                     |
|  10 | Surgical patches are applied to this base, incorporating features recently merged upstream or custom schedulers provided by customers.                                   |
|  11 | A primary challenge in this model is avoiding the perpetual fork of the Kubernetes codebase.                                                                             |
|  12 | Experimental AI-assisted tools in upstream SIG apps have helped compress development cycles from three to four months to about one week fully automated.                 |
|  13 | With some manual shepherding, delivery times can be reduced to within a day, significantly accelerating Kubernetes development and solution delivery.                    |
|  14 | GKE Frontier is defined as an internal operational model rather than a standalone product.                                                                               |
|  15 | Meta uses GKE Frontier for both training and inference workloads, requiring nodes to contact Meta production environments.                                               |
|  16 | Meta requested a custom Ubuntu image to bypass the locked-down and immutable nature of the default Container OS.                                                         |
|  17 | Collaboration resulted in the creation of a GKE upgrade excluded tag to signal when workloads should be excluded from node pool updates.                                 |
|  18 | This tag was shipped to Meta's cluster quickly through the Frontier process.                                                                                             |
|  19 | Google daemon sets, such as the TPU device plugin, previously updated automatically during control plane upgrades, causing operational conflicts.                        |
|  20 | Meta requested a change to the daemon set update strategy to on delete to gain control over rollouts across all nodes.                                                   |
|  21 | This customization was implemented through Frontier, allowing Meta to manage the timing and execution of daemon set updates.                                             |

# Video

[![Video thumbnail](https://img.youtube.com/vi/00CqTnLQTF0/hqdefault.jpg)](https://www.youtube.com/watch?v=00CqTnLQTF0)

[Watch on YouTube](https://www.youtube.com/watch?v=00CqTnLQTF0)
