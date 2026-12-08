---
layout: default
title: "OpenFeature Update from the Maintainers - Jonathan Norris & Todd Baert, Dynatrace"
nav_order: 79
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Jonathan Norris and Todd Bart, maintainers of OpenFeature, presented the project’s rapid growth, highlighting nearly 300 providers across 51 vendors and over 100 million SDK downloads per quarter."
resource: "https://www.youtube.com/watch?v=pcueRkjPQLk"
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

Jonathan Norris and Todd Bart, maintainers of OpenFeature, presented the project’s rapid growth, highlighting nearly 300 providers across 51 vendors and over 100 million SDK downloads per quarter.
They detailed recent technical advancements, including new Dart and C++ SDKs, spec updates that remove global singleton dependencies, and significant improvements to FlagD such as fractional V3 support, FIPS 140 mode, and real-time updates via the OFREP protocol.
The speakers also introduced a new Provider TCK for automated compliance testing and discussed the development of AI agent skills that have improved LLM performance in interacting with OpenFeature.
Additionally, they outlined governance changes, including the expansion of the technical committee and the addition of new board members, while emphasizing the project’s trajectory toward becoming a graduated CNCF project.
The session concluded with a discussion on how feature flags are increasingly integrated with observability and AI-driven development workflows to enable fine-grained control and automated remediation in modern software delivery.

# Main Points

|   # | Main point                                                                                                                                                |
| --: | --------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | OpenFeature is an open specification providing a vendor-agnostic API for feature flagging that integrates with various management tools.                  |
|   2 | The community has experienced significant growth, with nearly 300 providers across 51 vendors and over 100 million SDK downloads per quarter.             |
|   3 | Major vendors such as Datadog, Cloudflare, Google Cloud, and Vercel now use OpenFeature as their native SDK or have first-class support.                  |
|   4 | New SDKs have been introduced for Dart and C++, with the C++ SDK approaching version 1.0 and including an in-process FlagD implementation.                |
|   5 | Spec version 0.90 removes the requirement for a global singleton, introduces provider-owned lifecycle events, and adds a bound domain concept.            |
|   6 | The multi-provider spec is being hardened to support multiplexing different flag sources, which is popular for migrations between vendors.                |
|   7 | FlagD improvements include support for fractional V3 targeting, treating disabled flags as successful evaluations, and consistent numeric range handling. |
|   8 | The OpenFeature Remote Evaluation Protocol (OFREP) now supports real-time updates via Server-Sent Events and Gzip compression.                            |
|   9 | FlagD features experimental incremental gRPC sync for large payloads, custom headers, and FIPS 140 mode for regulated environments.                       |
|  10 | A Provider TCK (Test Compliance Kit) allows vendors to run a standardized suite of tests against their backend to ensure spec compliance.                 |
|  11 | Agent skills for OpenFeature are in development, improving AI agent interaction with the framework and raising evaluation success rates significantly.    |
|  12 | Governance changes include new board members and an expanded technical committee, with ongoing efforts to recruit more maintainers.                       |
|  13 | A free, self-paced feature flagging course is available through LFX to help users learn OpenFeature and general flagging practices.                       |
|  14 | The project aims to become a graduated CNCF project within the next year, solidifying its status as an industry standard.                                 |
|  15 | Vendors increasingly rely on OpenFeature SDKs and FlagD as the evaluation engine to avoid duplicating maintenance efforts.                                |
|  16 | Feature flags are becoming critical for managing high-velocity development, especially in AI-first companies shipping code at scale.                      |
|  17 | Integrating feature flags with observability and telemetry enables fine-grained control and automated remediation of workloads.                           |
|  18 | OFREP adoption is growing, with implementations in Go Feature Flag, DevCycle, and Datadog supporting real-time flag updates.                              |

# Video

[![Video thumbnail](https://img.youtube.com/vi/pcueRkjPQLk/hqdefault.jpg)](https://www.youtube.com/watch?v=pcueRkjPQLk)

[Watch on YouTube](https://www.youtube.com/watch?v=pcueRkjPQLk)
