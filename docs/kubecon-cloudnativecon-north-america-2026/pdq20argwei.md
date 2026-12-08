---
layout: default
title: "The Race to Standardize AI Observability - Liudmila Molkova, Google & Trask Stalnaker, Microsoft"
nav_order: 352
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "This presentation addresses the critical need for observability in AI applications, highlighting that while the OpenTelemetry protocol has become the standard for transport, the lack of standardize..."
resource: "https://www.youtube.com/watch?v=pDQ20aRgweI"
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

This presentation addresses the critical need for observability in AI applications, highlighting that while the OpenTelemetry protocol has become the standard for transport, the lack of standardized data structures creates significant challenges.
The speakers demonstrate how different AI instrumentation libraries use inconsistent schemas and attribute names, making tasks like cost tracking, evaluation, and troubleshooting error-prone and difficult to scale.
To resolve this, the OpenTelemetry community is promoting GenAI semantic conventions, which define a unified structure for attributes, metrics, and message shapes across agents, tools, and inference calls.
They introduced OpenTelemetry Weaver, a tool that validates telemetry against these conventions, and a conformance suite to help developers ensure their instrumentations are compliant.
The talk concludes by outlining the roadmap for stabilizing these conventions, with a goal to release a stable core set of metrics by March 2027, while continuing to evolve support for emerging AI patterns and collaborating with the broader ecosystem to drive adoption.

# Main Points

|   # | Main point                                                                                                                                           |
| --: | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | AI applications require observability for performance, alerting, troubleshooting, evals, cost tracking, guardrails, and training data.               |
|   2 | Most AI instrumentation has settled on the OpenTelemetry API, but standardization of data structure remains incomplete.                              |
|   3 | A demo application using vibe-coded AI instrumentation revealed unclear traces, repeated spans, and missing context in tool calls.                   |
|   4 | Different AI libraries use distinct schemas for telemetry, causing discrepancies in token counting and cost estimation.                              |
|   5 | Instrumentations do not consistently report metrics, forcing users to derive token counts from spans, which is error-prone and breaks with sampling. |
|   6 | GenAI semantic conventions define standard attributes and value shapes for agents, tool execution, inference, and retrieval.                         |
|   7 | Standard conventions allow backends to build universal views of agent conversations without needing library-specific logic.                          |
|   8 | Conventions define a set of metrics for tokens, latency, and failures, replacing complex span-based queries.                                         |
|   9 | OpenTelemetry builds a common layer for GenAI instrumentation to handle the volume of new libraries and API variations.                              |
|  10 | Conformance tests using the Weaver tool validate telemetry against semantic conventions to ensure attribute accuracy.                                |
|  11 | The community embraces AI in development processes, using agents for code review and context provision to maintain quality.                          |
|  12 | GenAI instrumentation has moved to dedicated repositories to allow faster development and community growth.                                          |
|  13 | Native OpenTelemetry support is increasing in platforms like GitHub Copilot, Anthropic Claude, and various agentic frameworks.                       |
|  14 | OpenTelemetry Weaver validates telemetry against YAML-defined conventions and generates documentation and code.                                      |
|  15 | A conformance suite tests scenarios across the ecosystem to identify gaps in instrumentation compliance.                                             |
|  16 | Stability is the top priority, with a push to stabilize core conventions for agents, tools, and inference by KubeCon Europe next year.               |
|  17 | Future work includes stabilizing features like MCP, A2A, embeddings, and evaluations based on community feedback.                                    |
|  18 | Collaboration with the Agentic AI Foundation helps define scenarios and taxonomies for AI usage telemetry.                                           |
|  19 | The core set of metrics for LLM calls, agents, and tools is targeted for stability in March of next year.                                            |
|  20 | Translation layers between different semantic conventions are expected to become unnecessary as adoption of standard conventions grows.              |

# Video

[![Video thumbnail](https://img.youtube.com/vi/pDQ20aRgweI/hqdefault.jpg)](https://www.youtube.com/watch?v=pDQ20aRgweI)

[Watch on YouTube](https://www.youtube.com/watch?v=pDQ20aRgweI)
