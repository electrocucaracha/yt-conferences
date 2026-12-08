---
layout: default
title: "Battle-tested Autoscaling Paradigms with KEDA - Jan Wozniak, Kedify & Christian Melendez, AWS"
nav_order: 126
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "In this KubeCon session, Keda maintainer Jan and AWS specialist Christian Melendez demonstrate the practical application of Keda for production auto-scaling using a live, CPU-based LLM quiz backend."
resource: "https://www.youtube.com/watch?v=epoX6spiUgI"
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

In this KubeCon session, Keda maintainer Jan and AWS specialist Christian Melendez demonstrate the practical application of Keda for production auto-scaling using a live, CPU-based LLM quiz backend.
The presentation highlights that while Prometheus is excellent for observability, its polling architecture can introduce latency unsuitable for real-time scaling, advocating instead for OpenTelemetry’s push-based model to ensure fresher metrics.
To enhance resilience against partial failures, the speakers showcase Keda’s scaling modifiers with dynamic fallbacks, allowing the system to seamlessly switch to backup metrics or static scales if primary sources fail.
Furthermore, they integrate Keda with the node autoscaler Cluster Autoscaler (referred to as Carpenter in the transcript) and utilize capacity buffers to maintain virtual headroom, significantly reducing pod provisioning times during rapid scale-out events.
Finally, the session addresses the unique challenges of scaling AI/ML workloads, recommending conservative scale-down policies and stabilization windows to prevent costly restarts of large models, thereby ensuring both high availability and cost efficiency.

# Main Points

|   # | Main point                                                                                                                                          |
| --: | --------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | Keda is a Kubernetes event-driven auto-scaling tool that extends HPA to support over 70 third-party scalars beyond CPU and memory.                  |
|   2 | The session demonstrated live auto-scaling using Keda for workloads and Cluster Autoscaler (Carpenter) for node capacity management.                |
|   3 | Metrics for auto-scaling are categorized into reactive (CPU/memory), proactive (load balancer/queues), and predictive (time-series patterns) types. |
|   4 | Prometheus is designed for observability with long retention and polling, which can introduce latency unsuitable for real-time auto-scaling.        |
|   5 | OpenTelemetry is recommended as an alternative for auto-scaling because it supports push-based metrics, ensuring fresher data and lower latency.    |
|   6 | Scaling modifiers allow for complex mathematical expressions and dynamic fallbacks to maintain resilience during partial metric source failures.    |
|   7 | Capacity buffers in Cluster Autoscaler create virtual headroom to reduce node provisioning time, enabling faster scale-out responses.               |
|   8 | Kedaify extensions allow scaling capacity buffers dynamically based on metric growth deltas rather than linear proportionality.                     |
|   9 | Two distinct scaling policies are required: one for workload pods and another for managing capacity buffer headroom.                                |
|  10 | For AI/ML workloads with long startup times, scaling to zero should be avoided in favor of maintaining a minimum replica baseline.                  |
|  11 | Stabilization windows for scaling down should be longer than the time required to start applications on fresh nodes to prevent thrashing.           |
|  12 | Node consolidation policies should be conservative, especially for GPU capacity, to avoid impacting running pods during scale-down events.          |
|  13 | OpenTelemetry collectors can handle both in-cluster and external metrics by keeping data local to the Keda scaler for optimal performance.          |

# Video

[![Video thumbnail](https://img.youtube.com/vi/epoX6spiUgI/hqdefault.jpg)](https://www.youtube.com/watch?v=epoX6spiUgI)

[Watch on YouTube](https://www.youtube.com/watch?v=epoX6spiUgI)
