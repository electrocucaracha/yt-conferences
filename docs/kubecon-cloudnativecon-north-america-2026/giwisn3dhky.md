---
layout: default
title: "The Promises We Keep at Scale: A Contract-Driven... Vasudev Bongale & Swati Shridhar Nair, LinkedIn"
nav_order: 197
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "LinkedIn’s compute infrastructure team presented their approach to defining platform Service Level Objectives (SLOs) for their Kubernetes platform, which supports over five million pods and 3,000 a..."
resource: "https://www.youtube.com/watch?v=giwISn3dHkY"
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

LinkedIn’s compute infrastructure team presented their approach to defining platform Service Level Objectives (SLOs) for their Kubernetes platform, which supports over five million pods and 3,000 applications.
The core methodology involves starting with user-centric promises rather than raw metrics, translating these into measurable SLOs across four key workload lifecycle stages: rollout, startup, running, and cleanup.
Specific SLOs include rollout success rates, scheduling latency, platform preparation time, and pod termination speed, each scoped to specific workload types and regions to ensure accurate attribution of failures.
The speakers emphasized the importance of categorizing failures to distinguish between platform issues and application errors, noting that this attribution drives platform improvements, such as dynamically adjusting progress deadlines to prevent false failures.
Finally, they highlighted that SLOs are an iterative process requiring continuous validation against known incidents, clear ownership of alerts, and a focus on keeping user promises rather than merely optimizing for green dashboards.

# Main Points

|   # | Main point                                                                                                                                                                              |
| --: | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | LinkedIn's Kubernetes platform runs over 5 million pods across more than 500,000 nodes, supporting over 3,000 applications with 100,000 weekly deployments.                             |
|   2 | The platform uses highly abstracted custom resources where users provide minimal YAML specifications, and the system generates the full pod spec and manages the lifecycle.             |
|   3 | Platform SLOs are derived from user promises rather than raw metrics, focusing on what users expect during rollout, startup, running, and cleanup stages.                               |
|   4 | The approach involves four steps: understanding user concerns, defining promises, measuring platform performance against those promises, and iteratively testing and evolving the SLOs. |
|   5 | Users experience the platform through workload lifecycle stages, requiring clear guarantees that the platform does not cause failures or delays in these phases.                        |
|   6 | Promises are translated into SLOs by defining scope, selecting specific Service Level Indicators (SLIs), and setting measurable objectives over a defined time window.                  |
|   7 | Workload readiness SLOs categorize failures to distinguish between application issues and platform infrastructure failures, ensuring only platform-caused issues count against the SLO. |
|   8 | Rollout success SLOs measure the percentage of rollouts that fail due to platform issues, requiring careful window selection to account for user activity volume.                       |
|   9 | Scheduling wait SLOs measure the time for eligible pods to bind to nodes, with thresholds varying by workload class such as batch, stateless, or stateful.                              |
|  10 | Platform prep SLOs measure the time taken by infrastructure init containers for setup, excluding application-specific initialization to isolate platform responsibility.                |
|  11 | Pod termination SLOs ensure pods are cleaned up within a threshold, as stuck terminating pods can impact rollouts and node maintenance operations.                                      |
|  12 | SLO breaches often reveal underlying issues such as external service dependencies, scheduler plugin constraints, or Kubernetes version bugs that require specific mitigation.           |
|  13 | Validating SLOs requires testing against known failures, ensuring alerts fire before breaches, and establishing clear ownership for response actions.                                   |
|  14 | Key takeaways include starting with promises rather than metrics, scoping metrics to answer single clear questions, and attributing failures before aggregating data.                   |
|  15 | The value of SLOs lies in keeping user promises and driving platform improvements, not merely in reporting green numbers or optimizing for appearance.                                  |
|  16 | Developing effective SLOs is an iterative process that requires continuous refinement based on real-world incidents and user feedback.                                                  |

# Video

[![Video thumbnail](https://img.youtube.com/vi/giwISn3dHkY/hqdefault.jpg)](https://www.youtube.com/watch?v=giwISn3dHkY)

[Watch on YouTube](https://www.youtube.com/watch?v=giwISn3dHkY)
