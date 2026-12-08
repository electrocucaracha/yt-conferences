---
layout: default
title: "OpenTelemetry in Your Pocket - Jason Plumb, Splunk"
nav_order: 16
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Jason Plum, an engineer at Splunk and maintainer of OpenTelemetry Android, presented a talk on the project’s evolution from a limited Java-based library to a stable, Kotlin-centric instrumentation ..."
resource: "https://www.youtube.com/watch?v=6G1qJoqn7HE"
youtube_stats:
  view_count: 0
  like_count: 1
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

Jason Plum, an engineer at Splunk and maintainer of OpenTelemetry Android, presented a talk on the project’s evolution from a limited Java-based library to a stable, Kotlin-centric instrumentation agent.
He clarified that the term "agent" refers to an instrumentation agent for Real User Monitoring (RUM), which helps developers track user interactions, screen transitions, and network calls to improve application experience and troubleshoot production issues.
A key focus of the presentation was the Domain Specific Language (DSL) provided for configuration, which offers a type-safe, Kotlin-based alternative to the complex Java SDK setup, allowing developers to easily configure exporters, global attributes, and specific instrumentations without the overhead of environment variables or YAML files that could impact mobile app startup times.
Plum demonstrated the system using a demo app called "Lazy Bones," showing how the agent captures end-to-end traces that stitch together mobile user actions and backend server responses, while also handling disk buffering for unreliable mobile networks.
The session concluded with a discussion on the project’s roadmap, including plans to support declarative configuration and expand the DSL, as well as an explanation of how telemetry is managed during offline periods through disk buffering.

# Main Points

|   # | Main point                                                                                                                            |
| --: | ------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | The speaker, Jason Plum, is a maintainer of OpenTelemetry Android and Kotlin projects at Splunk.                                      |
|   2 | The talk focuses on the OpenTelemetry Android agent and its Domain Specific Language (DSL) for configuration.                         |
|   3 | The term "agent" refers to an instrumentation agent, not AI or LLMs.                                                                  |
|   4 | OpenTelemetry Android originated from a Splunk project donated to the community in 2023.                                              |
|   5 | The initial version was Java-based with limited instrumentation and non-standard semantic conventions.                                |
|   6 | Real User Monitoring (RUM) aims to help developers improve user experience by tracking screen switches, clicks, and session duration. |
|   7 | RUM facilitates troubleshooting production issues on mobile devices where debuggers are not easily attached.                          |
|   8 | Mobile instrumentation helps create end-to-end traces from the user's device to backend services.                                     |
|   9 | The project supports Kotlin and is gradually integrating OpenTelemetry Kotlin APIs.                                                   |
|  10 | Key features include instrumentations for network calls, activity lifecycles, crashes, and network changes.                           |
|  11 | A simplified event API reduces the complexity of the standard Java API for eventing.                                                  |
|  12 | The project includes a demo app called "Astronomy Shop" and a library for disk buffering of signals.                                  |
|  13 | The DSL provides a type-safe, Kotlin-based configuration method with reasonable defaults.                                             |
|  14 | The OpenTelemetry Android agent reached version 1.0 in January, guaranteeing API stability and backward compatibility.                |
|  15 | Stable APIs include the agent, instrumentation, and session interfaces, while specific instrumentations remain under development.     |
|  16 | The DSL allows configuration of HTTP exporters, including URLs, headers, and compression settings.                                    |
|  17 | Disk buffering can be configured for cache size, export frequency, and storage location.                                              |
|  18 | Individual instrumentations can be enabled, disabled, or suppressed by name via the DSL.                                              |
|  19 | The DSL supports configuring trace sampling, semantic convention versions, and session lifetime.                                      |
|  20 | A live demo used an emulator to show the "Lazy Bones" app generating horror movie plots.                                              |
|  21 | The demo demonstrated trace stitching between the mobile app and a Python backend service.                                            |
|  22 | Telemetry included spans for activity lifecycles, HTTP calls, and custom events.                                                      |
|  23 | The DSL was chosen over declarative YAML configuration to avoid startup latency and lack of environment variables on mobile.          |
|  24 | Support for declarative configuration is planned for the future.                                                                      |
|  25 | The project roadmap includes stabilizing more components and expanding DSL features based on community feedback.                      |
|  26 | In airplane mode, telemetry is buffered on disk and exported when connectivity is restored, though old data may be lost.              |

# Video

[![Video thumbnail](https://img.youtube.com/vi/6G1qJoqn7HE/hqdefault.jpg)](https://www.youtube.com/watch?v=6G1qJoqn7HE)

[Watch on YouTube](https://www.youtube.com/watch?v=6G1qJoqn7HE)
