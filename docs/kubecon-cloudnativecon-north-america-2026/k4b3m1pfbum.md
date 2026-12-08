---
layout: default
title: "1000 Clusters, 1 Smarter Brain: The Next Evolution of... Anubhav Dhoot & Uttam Kumar, Salesforce"
nav_order: 353
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Salesforce’s Hyperforce platform team presented their journey in using AI to automate operations at scale, addressing critical bottlenecks that caused agent accuracy to drop to 25% despite increase..."
resource: "https://www.youtube.com/watch?v=k4b3m1pFbUM"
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

Salesforce’s Hyperforce platform team presented their journey in using AI to automate operations at scale, addressing critical bottlenecks that caused agent accuracy to drop to 25% despite increased data volume.
To resolve knowledge management issues where noisy Slack threads overshadowed authoritative runbooks, they implemented AI-driven curation skills to standardize data sources and adopted a hierarchical search model that prioritizes curated runbooks.
They also revamped their evaluation strategy by using an LLM-as-a-judge pipeline calibrated with a statistically significant subset of human feedback, overcoming engineer fatigue and ensuring consistent quality assessment.
Furthermore, the team redesigned their multi-agent architecture to include a planner, isolated sub-agents, and a critic agent, leveraging a proprietary dependency knowledge graph to provide topology awareness and improve root cause analysis accuracy.
These improvements resulted in a 60% reduction in mean time to troubleshoot, 60–80% accuracy in automated evaluations, and the ability to double their cluster fleet from 1,000 to 2,000 without adding headcount, saving approximately 900 man-hours per month.

# Main Points

|   # | Main point                                                                                                                                                                    |
| --: | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | Salesforce's Hyperforce platform provides managed Kubernetes services for various business units, scaling from 1,000 to 2,000 clusters with millions of pods.                 |
|   2 | Initial AI agent implementations for operations suffered from a drop in accuracy to 25% due to context bloat, hallucinations, and conflicting root causes.                    |
|   3 | Knowledge management was improved by curating noisy Slack threads and runbooks into a unified schema using AI skills like Slack Harvest and Runbook Writer.                   |
|   4 | A hierarchical search model replaced weighted vector similarity to prioritize authoritative runbooks over noisy chat logs, resolving the similarity trap.                     |
|   5 | Agent evaluation shifted from manual feedback to an automated LLM-as-a-judge pipeline using five rubrics, calibrated by a statistically significant sample of human feedback. |
|   6 | The multi-agent architecture was revamped to include a Planner, Sub-agents, and a Critic agent to enable multiple hypothesis testing, fault isolation, and self-verification. |
|   7 | A dependency knowledge graph was built to provide topology awareness, allowing agents to trace issues through service dependencies like CoreDNS and network interfaces.       |
|   8 | The system achieved a 60% improvement in mean time to troubleshoot and saved approximately 900 man-hours per month without adding headcount.                                  |
|   9 | Accuracy rates consistently exceeded 60% and touched 80% based on the automated evaluation pipeline, enabling the platform to triple in size.                                 |
|  10 | Future goals include building an ecosystem of interacting agents, enabling self-learning capabilities, and reducing costs through local model training.                       |
|  11 | The platform supports both reactive alert triage and proactive self-healing pipelines that identify anomalies using golden signals before alerts fire.                        |
|  12 | Contextual memory for troubleshooting sessions is currently maintained within Slack threads, though sharing temporary fix states across shifts remains a challenge.           |

# Video

[![Video thumbnail](https://img.youtube.com/vi/k4b3m1pFbUM/hqdefault.jpg)](https://www.youtube.com/watch?v=k4b3m1pFbUM)

[Watch on YouTube](https://www.youtube.com/watch?v=k4b3m1pFbUM)
