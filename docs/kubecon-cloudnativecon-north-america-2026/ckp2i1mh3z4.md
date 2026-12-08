---
layout: default
title: "Death by a Thousand Patches: How... Sharik Pahwa, AWS & Hardeep Singh Tiwana, Amazon Web Services"
nav_order: 124
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: 'This presentation by AWS experts Hardib and Shahik Fahawa addresses the critical issue of Kubernetes clusters entering a read-only state due to etcd database exhaustion, a phenomenon they term "dea...'
resource: "https://www.youtube.com/watch?v=CkP2i1mH3z4"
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

This presentation by AWS experts Hardib and Shahik Fahawa addresses the critical issue of Kubernetes clusters entering a read-only state due to etcd database exhaustion, a phenomenon they term "death by a thousand patches." The speakers explain that routine operations such as node lease renewals, scheduler retries, and frequent status updates generate full object revisions in etcd’s Multi-Version Concurrency Control (MVCC) system, which rapidly consumes storage quota.
They demonstrate how this leads to a "no space" alarm, blocking all write operations while existing pods remain running, resulting in a slow, cascading failure that is often harder to detect than a complete outage.
The session details the recovery process, emphasizing that compaction only marks old data for deletion, while defragmentation is required to actually reclaim disk space, a process that must be performed sequentially on each etcd node to avoid service disruption.
Finally, the presenters outline preventive strategies, including monitoring etcd metrics, implementing validating admission policies to limit annotation and status update sizes, and scheduling automated defragmentation to maintain cluster health.

# Main Points

|   # | Main point                                                                                                                                                                              |
| --: | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | Routine Kubernetes operations like node lease renewals and patch updates can cause etcd to turn read-only.                                                                              |
|   2 | A healthy cluster entering read-only state blocks writes such as pod deletions and deployments while running pods remain active.                                                        |
|   3 | Triggers for etcd bloat include scheduler retries, crash loop backoffs, node lease renewals, misconfigured controllers, annotations used as IPC, and job histories.                     |
|   4 | When etcd quota is exceeded, the system stops accepting new requests and returns MVCC database space exceeded errors.                                                                   |
|   5 | Monitoring should track both logical etcd database size and disk usage, as disk size may appear larger due to sparse files.                                                             |
|   6 | A read-only cluster is worse than an outage because pod status alarms remain green, leading to cascading failures and slow death.                                                       |
|   7 | The Kubernetes API server acts as a thin proxy to etcd, where all objects are written and tracked via the MVCC watch API.                                                               |
|   8 | Etcd clusters should use an odd number of nodes, typically three or five, as adding more nodes increases write overhead without improving throughput.                                   |
|   9 | MVCC creates a full object copy for every update to ensure readers are not blocked, leading to rapid storage consumption.                                                               |
|  10 | Compaction removes old versions by adding delete markers, but does not physically delete data or free disk space.                                                                       |
|  11 | Defragmentation is required to actually free up disk space after compaction and must be performed on every etcd node.                                                                   |
|  12 | Defragmentation should be executed one node at a time to avoid pausing reads and writes across the entire cluster.                                                                      |
|  13 | Recovery involves checking for no-space alarms, running compaction, and then performing defragmentation on all nodes.                                                                   |
|  14 | Preventive measures include setting up alerting for etcd size, applying validating admission policies to limit annotation and status update sizes, and moving heavy data to ConfigMaps. |
|  15 | Operators should schedule defragmentation or automate it when usage reaches 75% to prevent cluster failure.                                                                             |
|  16 | Teams must maintain a runbook for etcd recovery and understand the blast radius of read-only states.                                                                                    |

# Video

[![Video thumbnail](https://img.youtube.com/vi/CkP2i1mH3z4/hqdefault.jpg)](https://www.youtube.com/watch?v=CkP2i1mH3z4)

[Watch on YouTube](https://www.youtube.com/watch?v=CkP2i1mH3z4)
