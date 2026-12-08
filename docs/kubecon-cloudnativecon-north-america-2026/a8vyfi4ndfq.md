---
layout: default
title: "From Pending Pod to Ready Node: Declarative Worker... Matt Boersma & Mark Rossetti, Microsoft"
nav_order: 164
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "This presentation by Matt Borsma and Mark Rosetti from Microsoft explores strategies to reduce the latency between a Kubernetes pod entering a pending state and the completion of useful work, such ..."
resource: "https://www.youtube.com/watch?v=A8VYfi4NdFQ"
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

This presentation by Matt Borsma and Mark Rosetti from Microsoft explores strategies to reduce the latency between a Kubernetes pod entering a pending state and the completion of useful work, such as the first training step in a GPU workload.
The speakers argue that "pending" is merely a starting point for investigation, as significant time is spent on node bootstrapping, cluster joining, and container initialization, processes that are often repeated unnecessarily for every new worker.
To address this, they propose a two-loop design: a preparation loop that builds and validates custom node images containing pre-installed software and cached data, and a capacity loop that consumes these approved images during scale-out events.
Using a Ray training job on Azure as a case study, they demonstrate that while standard node images had a median time of 13 minutes and 10 seconds to reach the first training step, prepared images reduced this to 9 minutes and 23 seconds, highlighting that even minor delays in individual nodes can significantly impact overall job completion.
The talk concludes by emphasizing that while specific tools like Nodesmith and Cluster API were used, the core principle is a repeatable, validated process for preparing reusable infrastructure components, which can be adapted across various cloud platforms to ensure faster and more reliable workload deployment.

# Main Points

|   # | Main point                                                                                                                                         |
| --: | -------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | Pending pods often wait for node boot, cluster join, and workload initialization rather than just capacity.                                        |
|   2 | The core strategy is to move repeatable preparation work before demand occurs, validate the result, and reuse it for new workers.                  |
|   3 | Pending status is a starting point for investigation, not a diagnosis, as it can stem from placement, storage, or device issues.                   |
|   4 | A ready node is a prerequisite but not the finish line; useful work begins only after the application completes initialization.                    |
|   5 | Node joining involves infrastructure availability, booting, bootstrap configuration, and live trust exchanges that cannot be cloned.               |
|   6 | Reusable preparation includes software like containerd and CSI drivers, while live work like networking and volume mounts must occur on each node. |
|   7 | Spot instance lifetimes are decreasing, making rapid node readiness critical to perform useful work before deallocation.                           |
|   8 | Workload readiness requires suitable placement, sandbox setup, image pulling, and application dependencies to be resolved.                         |
|   9 | A Ray training job example shows that GPU driver initialization and worker registration add significant latency before useful work starts.         |
|  10 | Container image pools are not shared across workers, meaning repeated downloads and installations occur on every new node.                         |
|  11 | Preparing custom node images can save time, but the trade-off in complexity must be evaluated against the workload's needs.                        |
|  12 | The proposed design uses two loops: a preparation loop triggered by changes to build and approve images, and a capacity loop triggered by demand.  |
|  13 | Nodesmith is a project built with Cluster API that manages worker image definitions, builds, and approvals as Kubernetes resources.                |
|  14 | Measurements show prepared node images reduced the median time to the first training step from 13 minutes 10 seconds to 9 minutes 23 seconds.      |
|  15 | Node readiness times were similar for stock and prepared images, indicating that overlapping phases affect overall timing.                         |
|  16 | A single slow node can delay the entire distributed job, keeping expensive hardware idle during bootstrap failures.                                |
|  17 | Platform-specific tools like AKS prepared images, AWS AMI builders, and GKE content preparation offer similar benefits.                            |
|  18 | The common pattern across platforms is preparing versioned artifacts, consuming them via supported interfaces, and validating on fresh workers.    |
|  19 | Platform operators are accountable for policy and approval, while Kubernetes operators automate reconciliation and evidence collection.            |
|  20 | The goal is a repeatable process for preparing reusable parts and validating results, not just a one-time clever image.                            |

# Video

[![Video thumbnail](https://img.youtube.com/vi/A8VYfi4NdFQ/hqdefault.jpg)](https://www.youtube.com/watch?v=A8VYfi4NdFQ)

[Watch on YouTube](https://www.youtube.com/watch?v=A8VYfi4NdFQ)
