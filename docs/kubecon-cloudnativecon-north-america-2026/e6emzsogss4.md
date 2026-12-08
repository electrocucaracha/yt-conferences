---
layout: default
title: "Scaling AI Model Distribution with... Pavan Madduri, W.W.Grainger, Inc. & Wenbo Qi, ByteDance"
nav_order: 131
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: 'This session, presented by Pavan on behalf of co-speaker Wimbu, addresses the "thundering herd" problem in AI infrastructure, where multiple GPU nodes simultaneously downloading large model weights...'
resource: "https://www.youtube.com/watch?v=e6emzSogSs4"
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

This session, presented by Pavan on behalf of co-speaker Wimbu, addresses the "thundering herd" problem in AI infrastructure, where multiple GPU nodes simultaneously downloading large model weights from a central origin causes network saturation, high egress costs, and wasted accelerator time.
Dragonfly, a CNCF graduated project, solves this by acting as a peer-to-peer distribution layer for files and container images, ensuring that only one node fetches data from the origin while others share pieces locally, thereby reducing bandwidth costs by up to 99% in tested scenarios.
The presentation highlights two key contributions: native integration with Hugging Face and ModelScope hubs via the `dfget` command, and the Dragonfly Injector, which uses a mutating admission webhook to automatically inject peer-to-peer capabilities into pods without requiring changes to application code.
Additionally, the session outlines a multi-cloud pattern where Dragonfly minimizes cross-cloud egress fees by having a single seed peer cross the cloud boundary, with local nodes replicating data internally.
The project’s roadmap includes the development of a Python SDK, RDMA-based distribution, and bandwidth negotiation mechanisms to prevent bottlenecks within the peer mesh, with the community inviting contributions via its Slack channel and bi-weekly meetings.

# Main Points

|   # | Main point                                                                                                                                                                                          |
| --: | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | Dragonfly is a CNCF graduated project for peer-to-peer distribution of files and container images, addressing the thundering herd problem in AI infrastructure.                                     |
|   2 | The thundering herd problem occurs when multiple GPU nodes simultaneously download large model weights, saturating the origin server and causing significant egress costs and idle GPU time.        |
|   3 | Dragonfly solves this using two mechanisms: peer-to-peer distribution, where nodes share data pieces to reduce origin load, and preheating, which pushes artifacts to nodes before workloads start. |
|   4 | The project integrates natively with model hubs like Hugging Face and ModelScope, allowing a single seed peer to fetch data once and distribute it to other nodes via the mesh.                     |
|   5 | A new Dragonfly injector uses a mutating admission webhook to inject peer-to-peer plumbing into pods via annotations, eliminating the need for application code changes.                            |
|   6 | In multi-cloud scenarios, Dragonfly ensures that cross-cloud egress costs are paid only once per artifact by having a single seed peer cross the boundary while other nodes fetch locally.          |
|   7 | Contributing to Dragonfly involves integrating hub semantics into existing abstractions and minimizing changes to application code by leveraging Helm chart values.                                 |
|   8 | The project roadmap includes developing a Python SDK for model dataset distribution, implementing RDMA-based distribution between peers, and adding bandwidth negotiation across parent nodes.      |
|   9 | Dragonfly operates as an I/O layer distinct from GPU partitioning projects, focusing on fast delivery of model weights and images to GPUs.                                                          |
|  10 | Community engagement is available through a Slack channel and bi-weekly meetings, with contributions primarily written in Go.                                                                       |

# Video

[![Video thumbnail](https://img.youtube.com/vi/e6emzSogSs4/hqdefault.jpg)](https://www.youtube.com/watch?v=e6emzSogSs4)

[Watch on YouTube](https://www.youtube.com/watch?v=e6emzSogSs4)
