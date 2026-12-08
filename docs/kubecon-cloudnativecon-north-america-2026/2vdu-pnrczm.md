---
layout: default
title: "Fencing Tokens and the Three-Party Contract: What Most Distributed Locks... Benjamin Wang, Broadcom"
nav_order: 340
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: 'Benjamin Wang, a tech lead at Broadcom, presents a session on resolving common pitfalls in distributed logs by implementing fencing tokens and a "three-party contract" model.'
resource: "https://www.youtube.com/watch?v=2VDu-PnrczM"
youtube_stats:
  view_count: 50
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

Benjamin Wang, a tech lead at Broadcom, presents a session on resolving common pitfalls in distributed logs by implementing fencing tokens and a "three-party contract" model.
He explains that distributed environments are prone to failures like network partitions and zombie clients, which can cause stale writes and data corruption if only a two-party lock mechanism is used.
To address this, Wang introduces the concept of a fencing token, a monotonically increasing number issued by a coordination service that the target resource must validate against its high watermark to reject outdated requests.
He details the implementation of this model in his open-source project, Disco, which supports various primitives like leader election and provides utilities for gRPC and HTTP to enforce token validation transparently.
A live demo illustrates how the system successfully prevents a zombie client from overwriting data by returning a 409 Conflict error, while subsequent Q&A highlights considerations for multi-replica resource synchronization and the scalability of token generation in clustered backends like etcd.

# Main Points

|   # | Main point                                                                                                                                                                       |
| --: | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | The session addresses common pitfalls in distributed logs, specifically the risk of stale writes and data corruption caused by zombie clients acting on expired leases.          |
|   2 | Martin Kleppmann's fencing token concept is introduced as a solution where the lock service issues a monotonically increasing token to each client upon acquiring a lock.        |
|   3 | The target resource must validate incoming tokens against its highest received watermark, rejecting any token lower than this value to prevent stale writes.                     |
|   4 | The speaker proposes a three-party contract model involving the coordination service, the client application, and the target resource to ensure safety.                          |
|   5 | The coordination service manages lock ownership and issues fencing tokens, with etcd currently supported as a backend provider.                                                  |
|   6 | The client application is required to attach the fencing token to every request sent to the target resource using gRPC metadata or HTTP headers.                                 |
|   7 | The target resource enforces the contract by using interceptors or middleware to extract and validate the token against its high watermark.                                      |
|   8 | An open-source project named Disco is introduced as a distributed coordination framework that implements this three-party contract.                                              |
|   9 | Disco supports various primitives including locks, read-write locks, semaphores, and leader election through a pluggable provider architecture.                                  |
|  10 | A live demo demonstrates that when a zombie client attempts to write with an expired token, the target resource returns a 409 Conflict error.                                    |
|  11 | The speaker acknowledges that multiple replicas of the resource server require synchronization of watermarks to avoid split-brain issues.                                        |
|  12 | Questions regarding the token generator becoming a bottleneck in large distributed systems are addressed by noting that the lock service can be a cluster ensuring monotonicity. |
|  13 | Geographic zone support for the token generation process is currently not implemented but is identified as a future investigation area.                                          |

# Video

[![Video thumbnail](https://img.youtube.com/vi/2VDu-PnrczM/hqdefault.jpg)](https://www.youtube.com/watch?v=2VDu-PnrczM)

[Watch on YouTube](https://www.youtube.com/watch?v=2VDu-PnrczM)
