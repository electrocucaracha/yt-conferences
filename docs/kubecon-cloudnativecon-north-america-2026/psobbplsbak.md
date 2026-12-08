---
layout: default
title: "Sample Smarter, Not Harder (Or Not At All!) - Reese Lee, New Relic & Juliano Costa, Dash0"
nav_order: 81
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "In this KubeCon presentation, New Relic and Dash0 engineers demonstrate four distinct OpenTelemetry sampling strategies using the OpenTelemetry demo application to help teams reduce telemetry costs..."
resource: "https://www.youtube.com/watch?v=PSobbPLsbak"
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

In this KubeCon presentation, New Relic and Dash0 engineers demonstrate four distinct OpenTelemetry sampling strategies using the OpenTelemetry demo application to help teams reduce telemetry costs while maintaining critical visibility.
The session begins by highlighting the financial and infrastructure overhead of excessive data generation, introducing the concept of disabling unnecessary instrumentation at the source to prevent data creation entirely.
The presenters then showcase probabilistic sampling at the collector level, noting its simplicity but lack of context-awareness, which can lead to missing critical errors during high-traffic periods.
To address this, they introduce tail sampling, which allows for policy-based decisions such as retaining all error traces or high-latency requests, ensuring that important business flows are captured regardless of overall volume.
Finally, the talk features adaptive tail sampling, a Honeycomb-donated component that dynamically adjusts sampling rates to maintain a fixed telemetry budget even during traffic spikes, thereby protecting visibility into low-traffic but high-value services like checkout processes.
The presentation concludes with a summary of these techniques, emphasizing that while disabling instrumentation saves the most resources, adaptive sampling offers the best balance of cost control and comprehensive observability in dynamic production environments.

# Main Points

|   # | Main point                                                                                                                                           |
| --: | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | Teams sample telemetry primarily to reduce costs associated with vendor bills and infrastructure overhead.                                           |
|   2 | Sampling can be implemented at the SDK, collector, or backend levels, with earlier sampling reducing invisible costs like network hops and egress.   |
|   3 | Disabling unnecessary instrumentation is the first step to reduce data generation before it enters the pipeline.                                     |
|   4 | Probabilistic sampling is a simple method to reduce data volume but lacks the ability to filter based on specific attributes like errors or latency. |
|   5 | Tail sampling allows for policy-based decisions, such as keeping all errors or high-latency traces, while dropping the rest.                         |
|   6 | Tail sampling may miss critical low-traffic flows if high-traffic services dominate the data stream.                                                 |
|   7 | Adaptive sampling, currently in alpha and donated by Honeycomb, dynamically adjusts sampling rates to maintain a fixed budget.                       |
|   8 | Adaptive sampling learns from load patterns to prioritize important services, such as checkout flows, during traffic spikes.                         |
|   9 | The OpenTelemetry Collector applies sampling rules centrally, evaluating policies sequentially to determine which traces to keep.                    |
|  10 | Feature flags can be used to change telemetry behavior live without restarting services, enhancing operational flexibility.                          |
|  11 | The OpenTelemetry Demo application, featuring 24 microservices in 14 languages, was used to showcase these sampling strategies.                      |
|  12 | Perses, a CNCF project, was utilized for visualizing telemetry data and comparing sampling outcomes.                                                 |
|  13 | Adaptive sampling ensures that even during high-traffic events like Black Friday, critical business flows remain visible within budget constraints.  |
|  14 | The sampling decision process involves collecting all spans first, then applying configured policies to decide retention.                            |
|  15 | Users are encouraged to adopt sampling strategies that balance cost efficiency with the need for actionable diagnostic data.                         |

# Video

[![Video thumbnail](https://img.youtube.com/vi/PSobbPLsbak/hqdefault.jpg)](https://www.youtube.com/watch?v=PSobbPLsbak)

[Watch on YouTube](https://www.youtube.com/watch?v=PSobbPLsbak)
