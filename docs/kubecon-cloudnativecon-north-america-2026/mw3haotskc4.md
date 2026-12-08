---
layout: default
title: "Dashboards-as-Code: Easy to Ship, Easy to Get Wrong - Cecil Wöbker, remberg"
nav_order: 74
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: 'Cecil, co-founder and CTO of Remberg, shares how his B2B startup transformed its approach to monitoring by adopting "dashboards as code" to replace painful, manually maintained Grafana dashboards.'
resource: "https://www.youtube.com/watch?v=MW3hAotSkc4"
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

Cecil, co-founder and CTO of Remberg, shares how his B2B startup transformed its approach to monitoring by adopting "dashboards as code" to replace painful, manually maintained Grafana dashboards.
By leveraging AI to generate deterministic scripts within their CI/CD pipeline, the company now enables engineers to easily create and deploy individualized dashboards aligned with their specific microservices.
This streamlined process, which utilizes a Grafana sidecar for automatic loading, allows any engineer to submit dashboard changes via pull requests without requiring complex approvals, thereby empowering the team to better understand cluster workloads.
However, Cecil highlights common pitfalls, such as the need to explicitly allowlist Prometheus labels and ensuring data series consistency across pod restarts, as well as the risk of AI hallucinating invalid JSON fields.
Ultimately, he recommends investing time in this initial setup to foster a culture where engineers are motivated to contribute to platform engineering and maintain reliable, up-to-date observability tools.

# Main Points

|   # | Main point                                                                                                                                                 |
| --: | ---------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | Cecil is the co-founder and CTO at Remberg, a B2B startup with 60 employees that built a computerized maintenance management system for industrial assets. |
|   2 | The company runs an engineering team of 16 to 20 people and previously used hand-written Grafana dashboards for cluster and microservice statistics.       |
|   3 | Maintaining these manual dashboards was painful, often broken, and neglected due to the startup's focus on customer-facing features.                       |
|   4 | AI has made writing extensive JSON definitions for dashboards significantly easier, enabling engineers to better understand cluster workloads.             |
|   5 | Remberg implemented a CI/CD structure where scripts generate dashboards aligned to specific service structures and team ownership.                         |
|   6 | This script-based approach allows for complex yet deterministic dashboards that remain up to date without manual intervention.                             |
|   7 | The deployment process is automated using a Grafana sidecar that loads dashboard definitions into the cluster upon launch.                                 |
|   8 | Engineers can create dashboards by writing a script, committing the output via CI, and labeling the config map for the sidecar to detect.                  |
|   9 | This setup empowers the entire engineering team to create dashboards easily, requiring only a one-time investment in platform setup.                       |
|  10 | A common caveat is that Prometheus metrics do not export all labels by default, requiring an allow list to avoid "no data" errors.                         |
|  11 | Data series can shift over time due to pod restarts or rescaling, so dashboards must join on stable identifiers to remain consistent.                      |
|  12 | AI may hallucinate invalid JSON fields that are not compatible with Grafana, requiring validation against existing well-defined dashboards.                |
|  13 | The team does not use automatic review gates or approvals for dashboard changes, allowing any engineer to commit and push updates.                         |
|  14 | This low-friction approach motivates engineers to contribute to platform engineering and maintain their own monitoring tools.                              |

# Video

[![Video thumbnail](https://img.youtube.com/vi/MW3hAotSkc4/hqdefault.jpg)](https://www.youtube.com/watch?v=MW3hAotSkc4)

[Watch on YouTube](https://www.youtube.com/watch?v=MW3hAotSkc4)
