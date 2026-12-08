---
layout: default
title: "Triaging 4,700 Alerts/Month at $0.33 Each: Verkada's MCP Agent on Nine Pro... Rohan Sood & Adrian Ng"
nav_order: 272
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Adrian and Rohan from Verkada present their in-house SRE agent, an AI-driven tool designed to combat alert fatigue and streamline incident triage for their complex, high-scale cloud infrastructure."
resource: "https://www.youtube.com/watch?v=nAyT6lkeSVI"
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

Adrian and Rohan from Verkada present their in-house SRE agent, an AI-driven tool designed to combat alert fatigue and streamline incident triage for their complex, high-scale cloud infrastructure.
The system integrates with Slack to automatically analyze alerts, utilizing a serverless router to direct messages to specific Kubernetes clusters where an agent container, powered by Claude Opus 5.5 and over 80 read-only tools, performs deep-dive investigations.
By leveraging a stable prompt prefix for cost efficiency and storing triage records in a key-value store, the agent achieves a low per-alert cost of approximately 33 cents and a triage time of two minutes, while allowing teams to customize investigation logic via simple Markdown files.
To ensure accuracy, the team employs nightly replay evaluations and live A/B testing, and they are currently expanding the system into an "incident mode" that tracks long-term issues by reusing historical triage data.
The presentation concludes with key takeaways on the importance of deploying agents within the cluster for context, using message queues for reliability, and maintaining human oversight to validate AI-generated root cause analyses.

# Main Points

|   # | Main point                                                                                                                                                              |
| --: | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | Adrian is the Director of Engineering and Rohan is a Senior Infrastructure Engineer at Verkada, a cloud-managed platform for security devices.                          |
|   2 | Verkada manages 2.5 million devices and 30,000 customers, including over 100 Fortune 500 companies, with high-scale traffic of 1 million requests per second.           |
|   3 | The company faces alert fatigue due to complex microservices architecture, with on-call engineers receiving over 10 alerts daily.                                       |
|   4 | The SRE agent integrates with Slack to automatically provide root cause analysis and next steps for alerts, reducing manual triage time.                                |
|   5 | The system uses a serverless router to identify alert types and route them to specific Kubernetes clusters among nine production environments.                          |
|   6 | Each cluster operates an independent message queue and a deployment with three replicas running an agent container and MCP sidecars.                                    |
|   7 | The agent utilizes Claude Opus 5.5 and over 80 tools to investigate issues, with a maximum of 15 turns per investigation to balance depth and speed.                    |
|   8 | Triage records are stored in a key-value store with a seven-day TTL to enable context reuse for follow-ups and incident management.                                     |
|   9 | Per-team Slack channels allow teams to customize the agent's behavior by editing Markdown files, reducing maintenance burden for the platform team.                     |
|  10 | Evaluation methods include nightly replay evals using more powerful models and live A/B testing to monitor accuracy and prevent regressions.                            |
|  11 | Incident mode is under development to manage long-duration crises by leveraging stored triage history and continuous signal monitoring.                                 |
|  12 | In October, the SRE agent made 90,000 tool calls and completed 190 hours of investigation, covering 15 teams with approximately 70% accuracy.                           |
|  13 | Cost efficiency is achieved through prompt caching, keeping the average investigation cost at roughly 33 cents per alert.                                               |
|  14 | The project started as a hobby to address on-call frustration and is safe to ship because it is read-only and does not alter alert priorities.                          |
|  15 | Key lessons include deploying agents within clusters for context, using queues for reliability, and storing full triage data for future reference.                      |
|  16 | The team chose to build the solution in-house rather than using vendored products to better align with their specific infrastructure and workload needs.                |
|  17 | Spend caps and turn limits are enforced to control costs, ensuring the agent always produces a structured output even if the investigation is truncated.                |
|  18 | User feedback has been overwhelmingly positive, with the team iterating quickly on features like weekly digests and trend analysis.                                     |
|  19 | The architecture supports follow-up questions by retaining raw data and tool call history, allowing the agent to provide deeper insights without starting from scratch. |

# Video

[![Video thumbnail](https://img.youtube.com/vi/nAyT6lkeSVI/hqdefault.jpg)](https://www.youtube.com/watch?v=nAyT6lkeSVI)

[Watch on YouTube](https://www.youtube.com/watch?v=nAyT6lkeSVI)
