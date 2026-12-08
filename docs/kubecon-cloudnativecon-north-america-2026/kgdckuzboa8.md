---
layout: default
title: "(Maintainer) From FIFO to Fair Share: Extensible Queuing - Kateryna Nezdolii & Tony Allen"
nav_order: 214
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Katerina and Tony, Envoy maintainers, present a detailed overview of queue management policies within the Envoy proxy, explaining how queues determine request ordering, delay control, and fairness."
resource: "https://www.youtube.com/watch?v=kgDckuZBOA8"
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

Katerina and Tony, Envoy maintainers, present a detailed overview of queue management policies within the Envoy proxy, explaining how queues determine request ordering, delay control, and fairness.
They describe the default FIFO policy and introduce Adaptive LIFO, a merged feature that switches to last-in-first-out during overload to prioritize recent arrivals, though this can lead to high latency spikes for older requests.
To address this, they discuss CoDel, an open proposal that drops requests that have waited too long, trading increased error rates for controlled latency.
Finally, they introduce Stochastic Fair Queuing, a policy currently in review that uses random hash-based queue selection and the "power of two choices" algorithm to isolate noisy neighbors and ensure fair resource distribution among tenants.

# Main Points

|   # | Main point                                                                                                     |
| --: | -------------------------------------------------------------------------------------------------------------- |
|   1 | The queue in Envoy determines request ordering, delay control, and fairness within the proxy.                  |
|   2 | Requests flow through the HTTP connection manager, filter chain, and router to a worker-local connection pool. |
|   3 | If capacity is unavailable, requests wait in a pending queue local to the worker thread.                       |
|   4 | FIFO is the default queue policy, serving the oldest requests first as the backlog grows.                      |
|   5 | Queue policies are now extensible, with a clear boundary separating scheduling logic from pool mechanics.      |
|   6 | The pool owns pending streams and enforces circuit breakers, while the policy selects the next entry.          |
|   7 | Cancellation can remove any entry from the queue, requiring safe traversal during removal.                     |
|   8 | Benchmarks use Nighthawk clients and servers to simulate overloaded upstreams and noisy neighbors.             |
|   9 | Adaptive LIFO switches to last-in-first-out during overload to prioritize recent arrivals.                     |
|  10 | Adaptive LIFO uses high and low watermarks to prevent rapid mode switching between FIFO and LIFO.              |
|  11 | Thresholds for Adaptive LIFO are defined by absolute counts per connection pool queue.                         |
|  12 | Codel is an open PR proposal that manages queue age by dropping requests that wait too long.                   |
|  13 | Codel tracks the minimum delay observed during intervals to determine if requests should be shed.              |
|  14 | Codel can drop the oldest request if its wait time exceeds twice the configured target.                        |
|  15 | Codel operates independently of the underlying queue discipline like FIFO or Adaptive LIFO.                    |
|  16 | Using Codel with Adaptive LIFO reduces latency spikes but increases error rates due to dropped requests.       |
|  17 | Envoy exposes metrics such as pending request counts and overloaded pool counts for monitoring.                |
|  18 | Pool ready access lock and cell fields measure upstream capacity acquisition time, not queue wait time.        |
|  19 | Stochastic fair queuing is a proposal to address noisy neighbor problems through fair scheduling.              |
|  20 | Stochastic fair queuing uses a fixed number of queues selected consistently at random for tenants.             |
|  21 | The hash function for queue selection is perturbed periodically to prevent noisy neighbors from dominating.    |
|  22 | Power of two choices is used to select the shorter of two consistent queues to reduce collisions.              |
|  23 | Stochastic fair queuing isolates noisy neighbors, keeping their latency high while others remain unaffected.   |
|  24 | The stochastic fair queuing policy is currently in review and allows configuration of bucket counts.           |

# Video

[![Video thumbnail](https://img.youtube.com/vi/kgDckuZBOA8/hqdefault.jpg)](https://www.youtube.com/watch?v=kgDckuZBOA8)

[Watch on YouTube](https://www.youtube.com/watch?v=kgDckuZBOA8)
