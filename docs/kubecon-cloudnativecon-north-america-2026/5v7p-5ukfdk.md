---
layout: default
title: "Green Dashboards, Broken Clusters: Taming... Michael Aspinwall, Google & Alvaro Aleman, Baseten"
nav_order: 125
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "This presentation addresses the critical issue of stale informer caches in Kubernetes, which can cause controllers to read outdated data and create duplicate resources or fail to reconcile correctly."
resource: "https://www.youtube.com/watch?v=5v7P-5UKfdk"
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

This presentation addresses the critical issue of stale informer caches in Kubernetes, which can cause controllers to read outdated data and create duplicate resources or fail to reconcile correctly.
The speakers explain that traditional wall-clock timeouts are unreliable because they do not guarantee consistency, leading to scenarios where controllers mistakenly believe their writes have not been reflected in the cache.
To solve this, the team introduced three foundational improvements: comparable resource versions to allow clients to verify data freshness, new metrics to monitor informer lag, and a non-blocking consistency store that ensures controllers only proceed with reconciliation after their writes have been confirmed in the cache.
For the broader ecosystem, specifically the controller-runtime library, a consistent client was implemented that uses a write barrier to block reads until all prior writes are reflected in the shared cache, thereby providing read-your-own-writes semantics without requiring changes to user business logic.
The talk concludes by highlighting that while these solutions prioritize correctness and simplicity over raw performance, they effectively prevent cluster instability caused by cache lag, and future work will focus on improving granularity, supporting complex cache configurations, and optimizing locking mechanisms for better scalability.

# Main Points

|   # | Main point                                                                                                                                                                              |
| --: | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | Kubernetes controllers rely on an informer cache to read state, which can become stale relative to the API server, leading to read-after-write consistency issues.                      |
|   2 | Stale caches can cause controllers to duplicate resources or incorrectly delete them, especially when wall-clock timeouts expire before the cache catches up.                           |
|   3 | Comparable resource versions allow clients to determine if their cache is fresh enough to trust by comparing the resource version of a write against the cache's last synced version.   |
|   4 | Informer staleness metrics expose the lag between the API server and the client cache, enabling operators to detect and alert on cache delays.                                          |
|   5 | The consistency store replaces wall-clock timeouts with a deterministic check that ensures a controller's write has reached its cache before proceeding with reconciliation.            |
|   6 | In upstream Kubernetes, the consistency store is integrated into controllers like DaemonSet and StatefulSet to prevent duplicate pod creation during high churn.                        |
|   7 | Controller Runtime implements a consistent client that blocks reads until in-progress writes are reflected in the cache, ensuring read-your-own-writes semantics.                       |
|   8 | The consistent client in Controller Runtime uses a locking layer to prevent reads from seeing stale data while writes are in flight, prioritizing correctness over performance.         |
|   9 | Current limitations of the consistent client include issues with multi-namespace caches, generated names, and delete-all operations that do not return resource versions.               |
|  10 | Circuit breakers can be implemented for controllers reacting to external writes, such as node lifecycle controllers, to prevent API server overload during cache lag.                   |
|  11 | Deterministic testing harnesses are being developed to inject cache lag and dropped events, allowing controllers to be tested against stale cache scenarios.                            |
|  12 | Watch lag is most commonly caused by high pod churn in large clusters, but can also occur due to API server resource constraints or CRD decoding issues.                                |
|  13 | The API server's watch cache consumes significant memory to serve fast reads, creating a trade-off between memory usage and predictable performance in large clusters.                  |
|  14 | Future work includes adding resource versions to delete responses, supporting optimistic concurrency client-side, and improving the granularity of cache locking in Controller Runtime. |

# Video

[![Video thumbnail](https://img.youtube.com/vi/5v7P-5UKfdk/hqdefault.jpg)](https://www.youtube.com/watch?v=5v7P-5UKfdk)

[Watch on YouTube](https://www.youtube.com/watch?v=5v7P-5UKfdk)
