---
layout: default
title: "Hope Is Not a Rollout Strategy: Balancing (AI) Quality, Cost, and Risk... Todd Baert, Dynatrace"
nav_order: 46
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Todd Bart, a principal software engineer at Dynatrace and maintainer of the OpenFeature project, presents a strategy for balancing AI quality, cost, and risk through intentional experimentation in ..."
resource: "https://www.youtube.com/watch?v=gAnlfFZ2M-M"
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

Todd Bart, a principal software engineer at Dynatrace and maintainer of the OpenFeature project, presents a strategy for balancing AI quality, cost, and risk through intentional experimentation in production environments.
He argues that due to the non-deterministic nature of AI models, teams are often testing in production inadvertently, and the goal is to do so deliberately by controlling exposure, measuring outcomes, and reacting quickly.
Bart demonstrates this approach using a local AI-powered calculator workload, leveraging open-source CNCF tools such as OpenFeature, Flagd, OpenTelemetry, and the OpenFeature Operator to manage feature flags, collect telemetry, and update configurations without redeployment.
In the demo, he uses feature flags to enable guardrails against prompt injection, experiment with different LLM models for specific user cohorts, and adjust model temperature to improve answer consistency, all while monitoring real-time metrics in Grafana.
The presentation concludes by emphasizing that these tools, traditionally associated with SRE, can serve as developer tools for validating hypotheses and managing the complex trade-offs inherent in AI workloads, with all components being free and open source.

# Main Points

|   # | Main point                                                                                                                                            |
| --: | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | The presentation focuses on balancing AI, quality, cost, and risk through intentional experimentation in production environments.                     |
|   2 | AI workloads present specific challenges including non-determinism, high token costs, prompt injection risks, and numerous configuration knobs.       |
|   3 | The core strategy involves controlling exposure, measuring outcomes, and reacting quickly to changes without redeploying applications.                |
|   4 | OpenFeature and Flagd are used to manage feature flags, enabling evaluation context, targeting rules, and fractional rollouts.                        |
|   5 | OpenTelemetry provides observability through semantic conventions for feature flags and generative AI metrics such as tokens and duration.            |
|   6 | Feature flag maturity evolves from static environment variables to dynamic evaluation using ambient data and full operationalization.                 |
|   7 | The demo utilizes a local Kubernetes cluster with Ollama, Grafana, and a load generator simulating one thousand users.                                |
|   8 | The test workload is an LLM-powered calculator designed to objectively measure accuracy and consistency of model responses.                           |
|   9 | Enabling guardrails via feature flags successfully mitigates prompt injection attacks and reduces hijacked request metrics.                           |
|  10 | Targeting trial users with a smaller half-billion parameter model resulted in decreased accuracy, demonstrating the need for careful experimentation. |
|  11 | Adjusting the LLM temperature to zero for a subset of users improved answer consistency to one hundred percent.                                       |
|  12 | Metrics are segmented by flag variants to isolate the impact of specific configurations on overall system performance.                                |
|  13 | The combination of OpenFeature, Flagd, and OpenTelemetry creates a multiplicative effect for utility and safe deployment.                             |
|  14 | These tools transform traditional SRE practices into developer tools by enabling assertions and validation similar to unit testing.                   |
|  15 | Managing feature flag complexity requires governance, automation, and telemetry to prevent drift and prune stale flags.                               |
|  16 | While the demo uses deterministic math, real-world AI experiments rely on objective business metrics like conversion rates and latency.               |

# Video

[![Video thumbnail](https://img.youtube.com/vi/gAnlfFZ2M-M/hqdefault.jpg)](https://www.youtube.com/watch?v=gAnlfFZ2M-M)

[Watch on YouTube](https://www.youtube.com/watch?v=gAnlfFZ2M-M)
