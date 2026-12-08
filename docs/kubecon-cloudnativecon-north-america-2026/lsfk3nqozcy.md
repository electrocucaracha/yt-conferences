---
layout: default
title: "Just Keep Swimming: Benchmarking OSS Agent Memory on Kubernetes with... Henrik Rexed, Dynatrace"
nav_order: 178
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Hendrick Rexed, a Cloud Native Advocate at Dynatrace, presents a benchmark session comparing various open-source memory server solutions for AI agents, including MemOS, Mem Palace, Zep, Memo, and h..."
resource: "https://www.youtube.com/watch?v=LSFk3nqozcY"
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

Hendrick Rexed, a Cloud Native Advocate at Dynatrace, presents a benchmark session comparing various open-source memory server solutions for AI agents, including MemOS, Mem Palace, Zep, Memo, and his own project, MemKeys.
The session addresses the challenge of agent context loss by evaluating how different architectural patterns—ranging from pure embedding layers to temporal knowledge graphs and key-based storage—impact performance.
Using the K Agent framework and DeepSeek LLM, Rexed tests two primary scenarios: SRE investigations involving Kubernetes failures and a multi-agent coding crew using the B-MAD methodology.
The results indicate that while MemKeys showed higher token consumption and lower efficiency in SRE tasks due to inefficient search, it performed better in coding scenarios where context-rich key storage is advantageous.
Conversely, Mem Palace and Zep demonstrated strong efficiency and recall across both use cases, with Zep’s temporal knowledge graph offering distinct benefits for tracking changes over time.
The presentation concludes that the optimal solution depends heavily on the specific use case, with Mem Palace and Zep emerging as top performers for general efficiency, while emphasizing the importance of proper memory scoping and cleanup to avoid noise.

# Main Points

|   # | Main point                                                                                                                            |
| --: | ------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | The speaker is Hendrick Rexed, a cloud native advocate at Dynatrace and CNCF ambassador with a background in performance engineering. |
|   2 | The session benchmarks memory server solutions to improve agent context retention and reduce redundant tool usage.                    |
|   3 | Memory server architectures range from pure embedding layers to temporal knowledge graphs and key-based metadata storage.             |
|   4 | Common architectural layers include ingest operations for storing facts and operate operations for retrieving them.                   |
|   5 | Most memory solutions provide MCP (Model Context Protocol) integration to allow agents to interact with memory storage easily.        |
|   6 | Benchmarked solutions include MemOS, MemPalace, Zep (formerly Graphiti), Memo, and MemKeys.                                           |
|   7 | MemPalace organizes memory by wings and rooms, storing data in a temporal knowledge graph and vector index.                           |
|   8 | Zep uses a temporal knowledge graph to track when facts change, allowing agents to retrieve time-specific data.                       |
|   9 | MemKeys uses a key-store approach with metadata attributes to index memory efficiently for context-aware retrieval.                   |
|  10 | The benchmark environment uses KAgent, a Kubernetes operator, to define agents and connect them to MCPs.                              |
|  11 | A generic MCP layer was built to standardize connectivity across different memory servers for consistent testing.                     |
|  12 | OpenTelemetry support was contributed to several solutions to measure statistics like tool calls and data exchange.                   |
|  13 | Scenario one tests SRE agents on Kubernetes failures and API configuration issues using cold and warm memory states.                  |
|  14 | Scenario two tests a coding crew using the B-MAD methodology to build an expense approval application.                                |
|  15 | In the coding scenario, agents resume work after interruption and handle fact changes such as database type updates.                  |
|  16 | MemKeys consumed significantly more input tokens in SRE scenarios due to inefficient search retrieving too many facts.                |
|  17 | MemOS, Zep, and MemPalace showed positive efficiency gains in warm memory runs for SRE tasks.                                         |
|  18 | MemKeys performed better in coding scenarios where context attributes improved search efficiency and reduced token usage.             |
|  19 | Resource consumption analysis showed MemKeys had higher CPU usage during memory retrieval operations.                                 |
|  20 | Latency measurements indicated that Memo and MemOS took longer to add facts compared to other solutions.                              |
|  21 | MemPalace and Zep were identified as efficient winners for both SRE and coding use cases.                                             |
|  22 | The speaker noted that MemKeys is a new project with zero GitHub stars but showed potential in context-rich scenarios.                |
|  23 | A question was raised about memory scoping and isolation between different agents or conversation contexts.                           |
|  24 | The speaker acknowledged the need to investigate memory isolation features for security and privacy compliance.                       |
|  25 | The benchmark process involved significant effort to establish connectivity, telemetry, and standardized test scenarios.              |

# Video

[![Video thumbnail](https://img.youtube.com/vi/LSFk3nqozcY/hqdefault.jpg)](https://www.youtube.com/watch?v=LSFk3nqozcY)

[Watch on YouTube](https://www.youtube.com/watch?v=LSFk3nqozcY)
