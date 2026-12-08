---
layout: default
title: "The SRE Is Not Dead: What AI Taught... Muhammed Yunas Chirayath, Best Buy & Ajmal Ali kannu, Self"
nav_order: 196
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Mohammad Yunus and Ajmal, an SRE and application engineer from Best Buy, present a talk on leveraging AI for incident response without replacing human judgment."
resource: "https://www.youtube.com/watch?v=VWLqmL-WYl4"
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

Mohammad Yunus and Ajmal, an SRE and application engineer from Best Buy, present a talk on leveraging AI for incident response without replacing human judgment.
They argue that while AI excels at processing vast amounts of telemetry data, it often fails to identify root causes because it lacks critical operational context, such as recent deployment records, dependency health, and accurate service ownership.
Through three illustrative scenarios, they demonstrate how AI can misattribute issues—such as blaming a downstream service for upstream latency or missing a recent deployment—when this contextual data is disconnected or stale.
The speakers emphasize that these are not model intelligence failures but rather data and operational gaps, advocating for a "tool gateway" approach that provides AI with read-only, governed access to enriched, connected data sources.
They conclude that effective incident response requires a partnership where AI summarizes evidence and highlights uncertainties, while human engineers retain the responsibility for final decision-making and action, urging teams to start by improving data connectivity and alert quality rather than seeking a complete platform overhaul.

# Main Points

|   # | Main point                                                                                                                                                                           |
| --: | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
|   1 | AI excels at processing large volumes of logs and metrics but often lacks the specific operational context required for effective incident response.                                 |
|   2 | Green dashboards do not guarantee service health, as they may miss critical issues like query latency, data freshness, or upstream dependency failures.                              |
|   3 | Correlation between a recent deployment and an alert indicates where to investigate, but it does not prove root cause without further evidence.                                      |
|   4 | AI may identify the loudest service in a chain as the problem when the actual latency originated from an upstream dependency.                                                        |
|   5 | Stale ownership data can cause alerts to be routed to the wrong teams, delaying resolution and increasing mean time to recovery.                                                     |
|   6 | AI failures in incident response are typically data and operational problems, such as inconsistent naming conventions or disconnected telemetry, rather than a lack of intelligence. |
|   7 | Providing AI with a checklist of deployments, dependencies, owners, and SLO burn rates allows it to generate more accurate and actionable summaries.                                 |
|   8 | A tool gateway should mediate AI access to systems, enforcing read-only permissions, logging queries for audit, and enriching data with source and timestamp information.            |
|   9 | AI agents must explicitly state when information is missing or uncertain rather than hallucinating answers or assuming data does not exist.                                          |
|  10 | Access denied errors often stem from identity or token context issues rather than insufficient permissions, requiring clear understanding of the authorization path.                 |
|  11 | Effectiveness should be measured by the accuracy of generated hypotheses, the quality of evidence linked to claims, and qualitative feedback from on-call engineers.                 |
|  12 | Teams should start by connecting deployment records to alerts, paging based on SLO burn rates, and keeping ownership and dependency data fresh.                                      |
|  13 | The core principle is that telemetry tells you what happened, context explains why, and human judgment decides what to do next.                                                      |
|  14 | Feedback loops and post-incident reviews are essential for improving AI performance and addressing hallucinations in generated evidence.                                             |

# Video

[![Video thumbnail](https://img.youtube.com/vi/VWLqmL-WYl4/hqdefault.jpg)](https://www.youtube.com/watch?v=VWLqmL-WYl4)

[Watch on YouTube](https://www.youtube.com/watch?v=VWLqmL-WYl4)
