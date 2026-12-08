---
layout: default
title: "Edging Closer to AI Assisted Troubleshooting - AI Assisted Dashboard Analy... Vijay Samuel & Jing Hu"
nav_order: 60
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Vijay Samuel from eBay presents a framework for building reliable AI-driven observability tools, arguing that Large Language Models (LLMs) should not be used for raw data computation or identity ge..."
resource: "https://www.youtube.com/watch?v=J-etioEY_E4"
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

Vijay Samuel from eBay presents a framework for building reliable AI-driven observability tools, arguing that Large Language Models (LLMs) should not be used for raw data computation or identity generation due to high token costs and hallucination risks.
Instead, the proposed "Dashboard Analyzer" utilizes a hybrid approach where deterministic code handles data parsing, statistical analysis, and anomaly detection, while the LLM focuses solely on high-level reasoning, hypothesis generation, and synthesis.
This architecture employs sub-agents to process metrics, logs, and traces into condensed digests using techniques like LTTB downsampling and log template extraction, ensuring that the LLM receives only relevant, structured evidence rather than raw JSON.
To maintain trust and accuracy, the system enforces strict boundaries by programmatically generating unique identifiers for all findings, linking every hypothesis to verifiable deep links, and limiting the agent’s execution to a finite, bounded plan of action.
The presentation concludes by emphasizing that while LLMs are powerful for interpretation, the core intelligence of observability systems should remain rooted in established statistical methods and programmatic logic to ensure deterministic, auditable, and cost-effective troubleshooting.

# Main Points

|   # | Main point                                                                                                                                                                                   |
| --: | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | EBay operates with 2.8 billion live listings, 147 million active buyers, and a GMV of 79.6 billion across 190 markets.                                                                       |
|   2 | Dashboards provide curated angles for observability, where variables and panels allow users to investigate problems from different perspectives.                                             |
|   3 | Traditional AI troubleshooting using MCPs often stuffs raw JSON data into the context window, leading to high token costs and potential loss of critical facts.                              |
|   4 | Probabilistic LLM outputs can yield inconsistent results, which is undesirable for on-call engineers who require deterministic and accurate troubleshooting.                                 |
|   5 | The core principle of the presented solution is that the LLM should never perform computations; instead, code handles parsing, querying, and statistical analysis.                           |
|   6 | The dashboard analyzer tool accepts a dashboard link via MCP and outputs structured evidence containing hypotheses, findings, and deep links for verification.                               |
|   7 | Key design rules include reducing data in code, preventing the LLM from authoring identities like trace IDs, and enforcing tight execution budgets with finite loops.                        |
|   8 | Responsibilities are split so code generates statistics and patterns, while the LLM plans queries, analyzes findings, and synthesizes hypotheses.                                            |
|   9 | The workflow involves fetching dashboard metadata, planning meaningful queries, and simultaneously analyzing metrics, logs, traces, and annotations through distinct sub-agents.             |
|  10 | A synthesizer component uses a system prompt with SRE-specific knowledge to generate hypotheses and request follow-up queries within a bounded loop.                                         |
|  11 | Token reduction is achieved by converting raw data into digests using finite input and output schemas for each sub-agent.                                                                    |
|  12 | Metric analysis involves computing statistics like percentiles and trends in Go, detecting anomalies via Python, and using LTTB downsampling to compress time series while preserving shape. |
|  13 | Log analysis utilizes the Drain algorithm to create log templates, providing the LLM with unique patterns and counts rather than raw log lines.                                              |
|  14 | Trace analysis limits input to 12 traces, identifies causal spans, classifies errors and latencies, and generates a digest for a single LLM reasoning call.                                  |
|  15 | Trust is ensured by programmatically generating IDs for all findings, ensuring every hypothesis is tied to a verifiable finding with a specific timestamp or query.                          |
|  16 | The system is currently reasonably accurate for dashboard analysis and can be extended to handle SOPs, Kubernetes troubleshooting, and incident retrospectives.                              |
|  17 | The final takeaway is to leverage established statistical and machine learning techniques for data reduction and use LLMs only for reasoning and synthesis.                                  |
|  18 | MCP servers should remain stable, while the agent layer between them should be optimized to improve accuracy and prevent hallucinations.                                                     |

# Video

[![Video thumbnail](https://img.youtube.com/vi/J-etioEY_E4/hqdefault.jpg)](https://www.youtube.com/watch?v=J-etioEY_E4)

[Watch on YouTube](https://www.youtube.com/watch?v=J-etioEY_E4)
