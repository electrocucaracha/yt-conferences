---
layout: default
title: "Validating Kubernetes Workloads: Checklists and Best Practices - Panel"
nav_order: 382
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: 'The Kubernetes Working Group on Workload Conformance aims to define generic behavioral standards and verifiable tests to ensure applications act as "good citizens" within a cluster, ultimately crea...'
resource: "https://www.youtube.com/watch?v=7WPiAxxHuFc"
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

The Kubernetes Working Group on Workload Conformance aims to define generic behavioral standards and verifiable tests to ensure applications act as "good citizens" within a cluster, ultimately creating a CNCF conformance program for workloads.
The group’s primary focus is on establishing objective criteria for essential behaviors such as health checks, graceful shutdowns, and resilience to node disruptions, rather than enforcing specific implementation details or performance metrics.
While the initial scope targets default application configurations, the discussion highlighted the need to address security concerns, such as Software Bill of Materials (SBOMs) for vulnerability tracking, and the challenges of validating upgrade paths across different Kubernetes versions.
Participants emphasized that while testing upgrade compatibility is complex due to application-specific logic, the group can verify the use of supported API versions to ensure future compatibility.
The working group encourages community participation to refine these standards, starting with basic requirements and evolving to include specific needs for diverse workloads like databases and AI systems.

# Main Points

|   # | Main point                                                                                                                                                               |
| --: | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
|   1 | The working group aims to define generic conditions and behaviors for workloads to ensure they act as good citizens in Kubernetes clusters.                              |
|   2 | The primary goal is to create verifiable, objective tests that validate workload requirements rather than focusing on specific controllers.                              |
|   3 | The initiative intends to build a conformance testing suite to be vetted by the CNCF steering committee and SIG Architecture.                                            |
|   4 | The scope focuses on the workload layer, explicitly avoiding overlap with cluster infrastructure or AI infrastructure conformance programs.                              |
|   5 | A key objective is to allow application vendors to certify their products as "Kubernetes conformant applications" similar to cluster conformance.                        |
|   6 | The group plans to develop tooling that users can run to verify if their applications meet defined standards for safe operation.                                         |
|   7 | Initial focus areas include basic requirements such as health checks, readiness probes, graceful shutdowns, and surviving node disruptions.                              |
|   8 | The default configuration of an application is the current target, while specific deployment modes like Helm charts or operators are treated as separate configurations. |
|   9 | Performance testing is considered important but is deferred to later phases to start with a minimal standard of reliability and uptime.                                  |
|  10 | Participants suggested including Software Bill of Materials (SBOMs) to help cluster operators track CVEs and dependencies.                                               |
|  11 | The group is debating whether to mandate SBOMs or treat them as a "nice to have" requirement to avoid duplicating existing supply chain standards.                       |
|  12 | Establishing neutral requirements is challenging because different workloads like databases and AI services handle reliability differently.                              |
|  13 | The strategy is to start small with common basics and evolve the standard through community feedback and iteration.                                                      |
|  14 | Vendors currently test across multiple conformant Kubernetes distributions but face pressure from customers for better native integration.                               |
|  15 | Customers are increasingly demanding standardized handling of node drains, graceful shutdowns, and status reporting.                                                     |
|  16 | Testing upgrade and downgrade paths is complex due to application-specific logic, but checking for deprecated API usage is feasible.                                     |
|  17 | The group can verify if applications use supported API versions based on Kubernetes' N+3 support guarantee.                                                              |
|  18 | Runtime metrics and manifest analysis can be used to detect deprecated API server usage during conformance testing.                                                      |
|  19 | The working group invites ISVs and consumers to join the Slack channel and participate in meetings to shape the final spec.                                              |
|  20 | Feedback from the community is essential to ensure the conformance suite addresses real-world operational pain points.                                                   |

# Video

[![Video thumbnail](https://img.youtube.com/vi/7WPiAxxHuFc/hqdefault.jpg)](https://www.youtube.com/watch?v=7WPiAxxHuFc)

[Watch on YouTube](https://www.youtube.com/watch?v=7WPiAxxHuFc)
