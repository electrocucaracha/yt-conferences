---
layout: default
title: "Beyond Dashboards: A Semantic Layer for AI-Driven Observability in... Pronnoy Goswami, NVIDIA"
nav_order: 330
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Pranay, an engineer at NVIDIA, presents a four-layer architecture designed to resolve the unreliability of current AI observability integrations, which often fail due to data volume, lack of schema..."
resource: "https://www.youtube.com/watch?v=lIbzmHEwazM"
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

Pranay, an engineer at NVIDIA, presents a four-layer architecture designed to resolve the unreliability of current AI observability integrations, which often fail due to data volume, lack of schema, and unbounded queries.
The proposed solution leverages existing open-source tools like OpenTelemetry, Prometheus, and the Model Context Protocol (MCP) to create a type-constrained interface where AI agents interact with summarized, semantically enriched telemetry rather than raw data.
The architecture consists of instrumenting services with consistent semantic conventions, storing bounded metrics with exemplars to link to traces, exposing typed MCP tools that enforce schema constraints and provide provenance, and deploying agents that follow structured investigation loops with human oversight.
A live demo using synthetic data demonstrated how this system effectively identifies root causes, such as latency spikes in a payments service, by correlating metrics with distributed traces while maintaining low token usage and preventing hallucinations.
Key takeaways emphasize that raw telemetry is an unsuitable interface for LLMs, meaning must be added at the source and enforced at read time, and all system components must be bounded to ensure reliable, verifiable, and efficient incident resolution.

# Main Points

|   # | Main point                                                                                                                                                            |
| --: | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | The core problem in AI observability is a data meaning issue, not a lack of data, where raw telemetry overwhelms LLM context windows and lacks schema.                |
|   2 | Most AI integrations fail due to high data volume, missing schemas, unbounded queries, and lack of provenance, making results untrustworthy.                          |
|   3 | The proposed solution is a four-layer architecture using OpenTelemetry, Prometheus, MCP, and agents to enforce meaning at the data and read layers.                   |
|   4 | Layer one involves instrumenting services with OpenTelemetry SDKs and semantic conventions to ensure every signal carries consistent core context.                    |
|   5 | Layer two focuses on collecting and storing data while keeping metric cardinality bounded by avoiding high-cardinality labels like pod names or user IDs.             |
|   6 | High-cardinality context is moved to spans and logs, connected to metrics via exemplars to allow tracing without exploding time series.                               |
|   7 | Layer three introduces an MCP server that exposes typed, bounded tools instead of raw query access, ensuring inputs are validated against JSON schemas.               |
|   8 | The MCP server summarizes data by returning current values, baselines, and percentage changes rather than thousands of raw data points to save tokens.                |
|   9 | Every response from the MCP server includes the exact query used, providing provenance that allows humans to verify the agent's findings.                             |
|  10 | Layer four consists of agents that follow an SRE-like loop to scope blast radius, compare golden signals to baselines, and correlate changes with deploys.            |
|  11 | Agents use exemplars to jump from metric spikes to specific traces, enabling them to distinguish between symptoms and root causes.                                    |
|  12 | Guardrails ensure MCP tools are read-only by default, with agents proposing root causes with evidence rather than executing remediation actions.                      |
|  13 | Production lessons emphasize avoiding free-form group-by operations and using recording rules to pre-compute frequent queries for speed and cost efficiency.          |
|  14 | Hard timeouts and budgets per investigation are necessary to prevent long wait times during incidents caused by multiple tool calls.                                  |
|  15 | Caching slow-changing data like service lists and summarizing data inside the server are key strategies for reducing token usage and hallucination.                   |
|  16 | The approach is most effective when incidents span multiple services and failure patterns repeat, but less useful for single services with known runbooks.            |
|  17 | Implementation should start by enriching one critical service, wrapping the time series database into two or three typed tools, and running the agent in shadow mode. |
|  18 | Infrastructure-level signals from cloud providers can be added to the MCP server later as a phase two expansion once application-level context is established.        |
|  19 | The architecture relies on open standards and tools, allowing teams to integrate with existing observability stacks like Prometheus, Mimir, and Jaeger.               |
|  20 | W3C trace context propagation is critical for linking logs, spans, and metrics, enabling agents to correlate data across different telemetry types.                   |
|  21 | The final takeaway is that raw telemetry is the wrong interface for LLMs, and meaning must be added at the source and enforced at read time.                          |

# Video

[![Video thumbnail](https://img.youtube.com/vi/lIbzmHEwazM/hqdefault.jpg)](https://www.youtube.com/watch?v=lIbzmHEwazM)

[Watch on YouTube](https://www.youtube.com/watch?v=lIbzmHEwazM)
