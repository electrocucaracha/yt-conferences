---
layout: default
title: "OpenFeature as a Control Plane for... Simon Schrottner, Flagsmith & Juliano Costa, Dash0"
nav_order: 338
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "This presentation demonstrates how integrating OpenFeature with OpenTelemetry allows for dynamic, runtime control over telemetry data generation without requiring service restarts."
resource: "https://www.youtube.com/watch?v=tvc7MmpJ82Y"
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

This presentation demonstrates how integrating OpenFeature with OpenTelemetry allows for dynamic, runtime control over telemetry data generation without requiring service restarts.
The speakers illustrate that traditional methods of adjusting observability, such as changing environment variables or collector configurations, are inefficient and resource-intensive because they require deployments and still incur the cost of generating unnecessary data.
By using feature flags to evaluate context-specific rules, such as service name, environment, or request type, developers can selectively disable spans for non-critical operations like health checks or internal calls, significantly reducing CPU, memory, and network egress costs.
The demo shows that this approach can cut stored spans by over 50% and trace bytes by 31% while maintaining the ability to instantly increase verbosity for troubleshooting or adjust sampling rates per environment.
The presenters conclude by advocating for this "shift left" strategy, where data is prevented from being created rather than pruned later, and invite the community to explore this integration further to optimize observability budgets and performance.

# Main Points

|   # | Main point                                                                                                                                                                   |
| --: | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | The OpenTelemetry demo generates excessive trace data, making troubleshooting difficult due to high noise and storage costs.                                                 |
|   2 | Traditional methods for adjusting observability data, such as changing environment variables or collector configurations, require service restarts and deployments.          |
|   3 | OpenFeature enables runtime configuration of telemetry without redeployment by using feature flags to control data ingestion per service or request.                         |
|   4 | A simple on/off feature flag approach eliminates all telemetry data, which removes visibility needed for troubleshooting issues.                                             |
|   5 | A more granular approach uses feature flags to filter specific span types, such as exporting only input/output spans while dropping internal spans.                          |
|   6 | Filtering spans at the source reduces stored data by 55%, trace bytes received by 31%, and backend traffic by 17% compared to full ingestion.                                |
|   7 | The principle that the cheapest span is the one not created applies to saving CPU, memory, and network egress costs within the service.                                      |
|   8 | OpenFeature evaluation contexts allow dynamic rules based on semantic conventions like service name, span kind, and URL path to filter data.                                 |
|   9 | Dynamic rules can disable telemetry for specific components, such as health checks, while retaining useful data for other requests during runtime.                           |
|  10 | Sampling rates can be configured differently for production and staging environments using feature flags to prioritize data collection where needed.                         |
|  11 | Dynamic rules can automatically increase telemetry verbosity when error rates rise and decrease it when stability returns.                                                   |
|  12 | Configuring telemetry in the application is more efficient than pruning data in the collector, as it avoids the CPU and memory costs of generating and then discarding data. |
|  13 | The collector remains useful as a safety net for budget control and broader-scale sampling based on aggregated metrics.                                                      |
|  14 | The project demonstrates that OpenTelemetry and OpenFeature standards work well together to reduce observability costs.                                                      |
|  15 | The demo is available for experimentation in Python and Java, supporting OpenFeature compliance and OTLP export to any backend.                                              |
|  16 | The community is invited to collaborate on determining the future placement of this functionality within the CNCF ecosystem.                                                 |
|  17 | Initial performance tests showed no significant overhead from using OpenFeature for telemetry control, though rigorous benchmarks are needed.                                |
|  18 | Head-based sampling in the SDK is probabilistic, meaning requests have a set chance of being sampled based on the configured rate.                                           |
|  19 | Local error rate monitoring for dynamic telemetry adjustments is limited to the specific instance and does not account for multi-instance aggregates.                        |

# Video

[![Video thumbnail](https://img.youtube.com/vi/tvc7MmpJ82Y/hqdefault.jpg)](https://www.youtube.com/watch?v=tvc7MmpJ82Y)

[Watch on YouTube](https://www.youtube.com/watch?v=tvc7MmpJ82Y)
