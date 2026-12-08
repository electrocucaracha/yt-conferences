---
layout: default
title: "Surviving the Churn: Read Replicas and Controllers for Busy Kubernetes... Ryan Brewster, Anthropic"
nav_order: 195
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Ryan from Anthropic explains that maintaining stability in large Kubernetes clusters requires prioritizing structural isolation over mere scalability, as falling off the watch stream causes catastr..."
resource: "https://www.youtube.com/watch?v=F2FBQH6-S6U"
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

Ryan from Anthropic explains that maintaining stability in large Kubernetes clusters requires prioritizing structural isolation over mere scalability, as falling off the watch stream causes catastrophic failures due to metastable behaviors.
He highlights that lock contention between informers and controllers is a primary source of instability, recommending the use of copy-on-write persistent data structures to eliminate synchronization bottlenecks and prevent degradation spirals.
To further protect the control plane, he advocates for deploying caching proxies to decouple expensive read operations from the API server, thereby reducing lock contention and allowing the system to handle high churn rates more effectively.
Additionally, he suggests disabling the consistent list fallback to storage to prevent resource exhaustion and improving client watch handling to allow slow clients to stall and catch up from history rather than being immediately disconnected.
Ultimately, the talk emphasizes that while upstream optimizations expand the scalability frontier, operators must implement these isolation strategies to ensure the cluster remains operable during real-world bursts and failure modes.

# Main Points

|   # | Main point                                                                                                                                                  |
| --: | ----------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | Kubernetes clusters scale well only if components maintain state via watch streams; falling off the watch causes instability.                               |
|   2 | Operating at large scale introduces metastability, where graceful degradation to polling is impossible and can crash the control plane.                     |
|   3 | Consistent list requests without a resource version fall through to the storage layer if the API server watch cache lags by more than three seconds.        |
|   4 | Storage layer fall-through queries are expensive and can cause the storage layer to fail under high load.                                                   |
|   5 | Client libraries may silently remove resource version zero when pagination is used, reintroducing consistent list behavior and causing instability.         |
|   6 | Structural isolation is required to prevent individual client misbehavior or churn from toppling the entire cluster.                                        |
|   7 | Busy clusters are defined by mutation rate, payload size, and overall cluster size, all of which impact hydration costs and stability.                      |
|   8 | Minor network blips or slow clients can cause the API server to kick clients off the watch stream, leading to repeated reconnection failures.               |
|   9 | Every component in the cluster must tolerate the maximum level of churn to prevent degradation spirals.                                                     |
|  10 | Load tests often miss metastable behaviors where bursts of traffic knock well-behaved consumers off the watch stream.                                       |
|  11 | Running significantly under scale provides headroom to absorb bursts, but structural isolation is needed if operating near the frontier.                    |
|  12 | Lock contention in controllers occurs when readers hold locks too long, blocking informers from processing events and causing stale data.                   |
|  13 | Non-deterministic controllers acting on stale data can create duplicate resources, causing runaway churn and system failure.                                |
|  14 | Copy-on-write persistent data structures allow readers to take snapshots without acquiring read locks, eliminating synchronization bottlenecks.             |
|  15 | Although persistent data structures are slower than hash maps, the performance penalty is acceptable to avoid lock contention.                              |
|  16 | Kubernetes 1.37 improved API server lock contention by shrinking read lock duration, and 1.38 will use atomic pointers to eliminate locks entirely.         |
|  17 | Caching proxies in front of the API server structurally decouple expensive reads from the control plane, reducing lock contention and network egress.       |
|  18 | Caching proxies allow traffic steering, such as directing lease renewals to specific backends to ensure leader election reliability.                        |
|  19 | Disabling the consistent list fallback to the storage layer is recommended to prevent load from propagating to critical components.                         |
|  20 | API Priority and Fairness (APF) budgets are useful for throttling mutations but have limitations in predicting read request costs.                          |
|  21 | Slow clients can impose backpressure on other watchers; using the shared watch cache history allows clients to stall and catch up without being kicked off. |
|  22 | Kubernetes 1.38 aims to improve watch handling so that one stalled client does not kick off healthy watchers.                                               |
|  23 | Operators should monitor for controllers falling off the watch stream, as this is a primary indicator of cluster instability.                               |
|  24 | Structural isolation and robust handling of slow clients are essential for maintaining stability in large, diverse Kubernetes environments.                 |

# Video

[![Video thumbnail](https://img.youtube.com/vi/F2FBQH6-S6U/hqdefault.jpg)](https://www.youtube.com/watch?v=F2FBQH6-S6U)

[Watch on YouTube](https://www.youtube.com/watch?v=F2FBQH6-S6U)
