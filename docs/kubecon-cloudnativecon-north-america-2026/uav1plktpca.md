---
layout: default
title: "Catching Ghosts in the Machine: Hallucination... Raj Bhensadadia & Prschita Prschita, Apple"
nav_order: 94
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: 'Prashita, an engineering manager at Apple, presents a framework for detecting and mitigating hallucinations in root cause analysis (RCA) agents, using the "Astronomy Shop" open telemetry demo to il...'
resource: "https://www.youtube.com/watch?v=Uav1PlKtpCA"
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

Prashita, an engineering manager at Apple, presents a framework for detecting and mitigating hallucinations in root cause analysis (RCA) agents, using the "Astronomy Shop" open telemetry demo to illustrate how agents can confidently provide incorrect diagnoses.
The talk identifies three primary failure modes—hallucinated root causes, cost amplification, and overstated confidence—and categorizes specific observability hallucinations into metric, topological, and temporal errors, such as attributing latency to the wrong service or misidentifying service dependencies.
To address these issues, the presentation proposes a detection architecture that integrates runtime guardrails with inline evaluation, ensuring that every claim made by the agent is validated against real-time infrastructure data from sources like Prometheus, service graphs, and Kubernetes.
A comparative demo shows that while an unguarded agent produces a plausible but incorrect RCA, the same agent equipped with these checks successfully identifies the true root cause by correcting its own errors through evidence-based feedback loops.
The session concludes by emphasizing the necessity of human-in-the-loop oversight, continuous agent operations, and a balanced approach to guardrails to ensure service reliability and prevent operational errors in autonomous AI systems.

# Main Points

|   # | Main point                                                                                                                                                                                                                 |
| --: | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | Prashita, an engineering manager at Apple, presents on hallucination detection and observability agents, referring to hallucinations as "ghosts in the machine."                                                           |
|   2 | The presentation uses the Astronomy Shop, an open telemetry demo, to simulate incident root cause analysis (RCA) agents and guardrails using open-source libraries.                                                        |
|   3 | RCA agents can improve incident response but may hallucinate, leading to incorrect operational decisions and reduced service reliability.                                                                                  |
|   4 | Three primary failure modes of RCA agents are identified: hallucinated root cause, cost amplification from unbounded queries, and overstated confidence based on partial evidence.                                         |
|   5 | Guardrails are runtime checks that bound agent actions and claims, categorized into cost control, execution safety, output accuracy, and confidence gating.                                                                |
|   6 | Evaluation measures agent quality through inline deterministic checks and non-deterministic LLM-as-a-judge assessments, with deterministic checks overriding others.                                                       |
|   7 | Guardrails and evaluation are interdependent; evaluation provides the verdict on evidence and confidence, while guardrails enforce these verdicts at runtime.                                                              |
|   8 | A demo shows an agent without checks incorrectly attributing latency to the wrong service and misidentifying dependencies and deployment timelines.                                                                        |
|   9 | Three specific observability hallucinations are detailed: metric hallucination (wrong service metric), topological hallucination (incorrect service dependency), and temporal hallucination (incorrect deployment timing). |
|  10 | Guardrails for metric hallucinations require matching namespace and service labels against incident data to verify metric relevance.                                                                                       |
|  11 | Topological hallucinations are addressed by comparing agent claims against trace spans, service configurations, and service topology graphs.                                                                               |
|  12 | Temporal hallucinations are mitigated by comparing deployment records and change parameters, such as namespace and time, against incident timelines.                                                                       |
|  13 | The detection architecture involves three steps: agent investigation with runtime guardrails, inline evaluation with deterministic and LLM checks, and policy application to enforce accuracy.                             |
|  14 | When conflicts are detected, the agent revises its investigation with bounded retries to resolve issues before proceeding to resolution.                                                                                   |
|  15 | Remediation requires explicit human-in-the-loop approval, dry runs, auditing, and the ability to roll back changes to ensure safety.                                                                                       |
|  16 | Open-source libraries like DP, RAS, Nemo Guardrails, and AI Ops Lab can be used to build guardrails and evaluations for agent claims.                                                                                      |
|  17 | A second demo demonstrates that enabling checks allows the agent to correct its initial hallucinations and identify the correct root cause using infrastructure data.                                                      |
|  18 | Guardrails have trade-offs, such as potentially ending investigations too early or delaying valid findings, requiring careful calibration of enforcement frequency.                                                        |
|  19 | Future directions include continuous agent operations, human authority and accountability, ongoing outcome verification, and independent runtime supervision.                                                              |
|  20 | Key takeaways emphasize running evaluations, validating claims against evidence, enforcing guardrails, and maintaining human oversight for remediation.                                                                    |
|  21 | The goal is to reduce hallucinations, improve service availability, and prevent on-call engineers from chasing incorrect leads generated by AI agents.                                                                     |

# Video

[![Video thumbnail](https://img.youtube.com/vi/Uav1PlKtpCA/hqdefault.jpg)](https://www.youtube.com/watch?v=Uav1PlKtpCA)

[Watch on YouTube](https://www.youtube.com/watch?v=Uav1PlKtpCA)
