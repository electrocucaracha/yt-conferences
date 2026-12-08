---
layout: default
title: "OTel Blueprints: Prescriptive Patterns... Dan Gomez Blanco, New Relic & Lukasz Ciukaj, Cisco Splunk"
nav_order: 3
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "The presentation addresses the complexity and fragmented adoption of OpenTelemetry, arguing that isolated, team-specific implementations often lead to broken context propagation, high costs, and a ..."
resource: "https://www.youtube.com/watch?v=-ZzFcxIYPg4"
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

The presentation addresses the complexity and fragmented adoption of OpenTelemetry, arguing that isolated, team-specific implementations often lead to broken context propagation, high costs, and a lack of correlation between infrastructure and application telemetry.
To solve this, the speakers introduce "OpenTelemetry Blueprints," a community-driven initiative that provides strategic, opinionated, and scoped guidance to help organizations adopt OpenTelemetry at scale, distinguishing these living strategic documents from standard technical documentation.
The session details the anatomy of these blueprints, which are structured to define target audiences, common challenges, general guidelines, and actionable implementation steps, ensuring they remain relevant through continuous community review and updates.
Three published blueprints were highlighted, covering non-Kubernetes infrastructure, Kubernetes workload telemetry platforms, and Kubernetes cluster observability, each emphasizing patterns such as central defaults, gateway architectures, and strict adherence to semantic conventions.
Finally, the speakers shared reference implementations from Mastodon, Adobe, and Skyscanner to provide real-world evidence of these strategies, encouraging the community to contribute new blueprints and share their own adoption experiences to further refine these best practices.

# Main Points

|   # | Main point                                                                                                                                                                  |
| --: | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | Different teams adopt OpenTelemetry for isolated use cases, leading to broken context, high costs, and lack of correlation between signals.                                 |
|   2 | The OpenTelemetry Blueprints initiative aims to provide strategic, opinionated guidance to address organizational complexity and accidental complexity in adoption.         |
|   3 | A blueprint is defined as a living, strategic document that solves common adoption challenges in specific environments, distinct from general documentation.                |
|   4 | Blueprints are scoped to specific challenges and opinionated, offering recommended best practices rather than a menu of all possible configurations.                        |
|   5 | The structure of a blueprint includes a summary, common challenges with defined scope, general guidelines with design patterns, and actionable implementation steps.        |
|   6 | Blueprints relate to each other through overlapping recommendations, extensions of scope, or prerequisites, creating a cohesive ecosystem of guidance.                      |
|   7 | The blueprint lifecycle begins with a proposal in the End User SIG, followed by scope definition, team formation, and review by DocSIG and relevant maintainers.            |
|   8 | Blueprints are maintained as living documents to reflect evolving best practices, new design patterns, and community feedback.                                              |
|   9 | Three blueprints have been published: for non-Kubernetes infrastructure, Kubernetes workload telemetry platforms, and Kubernetes cluster observability.                     |
|  10 | The non-Kubernetes blueprint recommends central agent management, collector gateway layers, and standardized semantic conventions to reduce fragmentation.                  |
|  11 | The Kubernetes workload blueprint suggests platform teams define central defaults, share telemetry ownership, and use managed gateways with tail sampling to control costs. |
|  12 | The Kubernetes cluster observability blueprint focuses on using native receivers, semantic conventions, and the OpenTelemetry Operator to capture invisible cluster events. |
|  13 | Reference implementations provide evidence-backed snapshots of how organizations apply OpenTelemetry, distinct from the continuously maintained blueprints.                 |
|  14 | Mastodon’s reference implementation uses one collector per namespace with tail sampling to manage high request volumes efficiently.                                         |
|  15 | Adobe’s reference implementation employs a three-tier topology with per-signal collectors to optimize resource utilization and reliability.                                 |
|  16 | SkyScanner’s reference implementation uses service mesh routing to direct telemetry to optimal collectors across multiple clusters for locality-based efficiency.           |
|  17 | Common patterns across blueprints include central defaults, gateway architectures, resource identity standardization, and treating configuration as a managed artifact.     |
|  18 | Organizations are encouraged to get involved by proposing new blueprints, sharing reference implementations, or contributing to existing initiatives via CNCF Slack.        |
|  19 | Collector deployment strategies can vary between one collector per signal for resource control or a single gateway with different memory limiters per pipeline.             |

# Video

[![Video thumbnail](https://img.youtube.com/vi/-ZzFcxIYPg4/hqdefault.jpg)](https://www.youtube.com/watch?v=-ZzFcxIYPg4)

[Watch on YouTube](https://www.youtube.com/watch?v=-ZzFcxIYPg4)
