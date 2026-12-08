---
layout: default
title: "Filter, Transform, Route:... Evan Bradley, Edmo Vamerlatti Costa, Jamie Danielson & Tyler Helmuth"
nav_order: 8
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "This workshop, led by engineers from Grafana Labs, Elastic, Honeycomb, and OpenTelemetry, introduces the OpenTelemetry Transformation Language (OTTL), which has recently reached version 1.0, ensuri..."
resource: "https://www.youtube.com/watch?v=1HyJGGQqIZQ"
youtube_stats:
  view_count: 0
  like_count: 3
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

This workshop, led by engineers from Grafana Labs, Elastic, Honeycomb, and OpenTelemetry, introduces the OpenTelemetry Transformation Language (OTTL), which has recently reached version 1.0, ensuring stability for production environments.
The session explains that OTTL provides a unified, domain-specific language for manipulating telemetry data within the OpenTelemetry Collector, allowing users to access every field in the OTLP payload through a hierarchical context model.
Presenters demonstrate practical applications, including using the transform processor to rename legacy attributes and redact sensitive data, as well as employing the filter processor to drop unwanted telemetry such as health checks.
Additionally, the workshop covers debugging techniques using the debug exporter, internal logs, and the OTTL playground, while also showing how to extend the collector by building custom processors with user-defined functions.
Finally, the team addresses performance considerations, advising users to select appropriate contexts for efficiency, and highlights new features like inline dynamic functions (lambdas) that enable complex transformations across lists and maps.

# Main Points

|   # | Main point                                                                                                                                                               |
| --: | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
|   1 | The workshop covers the OpenTelemetry Transformation Language (OTTL) for filtering, transforming, and routing telemetry within the OpenTelemetry Collector.              |
|   2 | OTTL reached version 1.0, ensuring stability for functions, syntax, and capabilities until version 2.0, with the specific release being collector contrib version 1.3.1. |
|   3 | The OpenTelemetry Collector uses pipelines composed of receivers, processors, and exporters to process data on the edge, supporting various deployment patterns.         |
|   4 | Before OTTL, components implemented disparate condition logic and complex business logic, leading to maintenance challenges and lack of standardization.                 |
|   5 | OTTL provides a general solution for transforming telemetry and defining conditions, allowing access to every field in the OTLP payload.                                 |
|   6 | OTTL is driven by the collector's internal data format, PData, which guarantees a consistent hierarchical structure for all data processing.                             |
|   7 | The OTLP data model consists of a hierarchy of Resource, Instrumentation Scope, and signal-specific data (spans, logs, metrics).                                         |
|   8 | OTTL contexts define accessible fields, allowing users to reach up the hierarchy from specific signals to their associated resources and scopes.                         |
|   9 | OTTL statements consist of a function to modify data and an optional where clause for conditional execution based on boolean expressions.                                |
|  10 | Debugging tools include the debug exporter for viewing data flow, debug logs for tracing statement execution, and the OTTL playground for sandbox testing.               |
|  11 | The debug exporter shows the exact location and values of fields in the data model, helping users identify correct paths for transformations.                            |
|  12 | Debug logs provide step-by-step execution details, showing data states before and after each statement and whether conditions matched.                                   |
|  13 | The OTTL playground is a web-based UI built with WebAssembly that allows users to test statements and view results without running a collector.                          |
|  14 | A practical example demonstrated using the filter processor to drop health check spans and the transform processor to redact sensitive data.                             |
|  15 | The routing connector was used to direct specific AI-related spans to a different destination while keeping other telemetry in the main pipeline.                        |
|  16 | Order of operations is critical in OTTL, as statements execute sequentially and later statements see the output of previous ones.                                        |
|  17 | Users can extend the transform processor by creating a custom collector using the OpenTelemetry Collector Builder (OCB).                                                 |
|  18 | Custom OTTL functions can be added to the transform processor by implementing a new factory and defining the function logic in Go.                                       |
|  19 | The custom collector approach allows enterprises to add specific processing logic without upstreaming changes to the main repository.                                    |
|  20 | Renaming legacy attributes is a common use case, utilizing the set function with where clauses to ensure safe conditional updates.                                       |
|  21 | The filter processor uses conditions to drop telemetry items, such as spans matching specific name patterns via regular expressions.                                     |
|  22 | OTTL operates on individual items within the transform context, meaning dropping a parent span does not automatically drop its children.                                 |
|  23 | New features include inline dynamic functions or lambdas, which allow looping over lists and maps for complex transformations.                                           |
|  24 | Performance considerations include using the most efficient context for operations, such as filtering at the resource level rather than the data point level.            |
|  25 | AI models have improved in generating OTTL statements due to the open-source nature of the code and stable 1.0 syntax.                                                   |
|  26 | Configuration complexity can be managed using YAML pipe strings, anchors, or multiple config files to organize OTTL statements.                                          |
|  27 | The community encourages building custom collectors to simplify configurations and add specialized functions as needed.                                                  |

# Video

[![Video thumbnail](https://img.youtube.com/vi/1HyJGGQqIZQ/hqdefault.jpg)](https://www.youtube.com/watch?v=1HyJGGQqIZQ)

[Watch on YouTube](https://www.youtube.com/watch?v=1HyJGGQqIZQ)
