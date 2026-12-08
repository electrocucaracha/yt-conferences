---
layout: default
title: "The Seams Are the Trap: Agent Fleets from CNCF Parts... Aleksander Slominski & Mariusz Sabath, IBM"
nav_order: 113
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "The speaker presents an open-source architecture for managing AI agent fleets on Kubernetes by leveraging existing ecosystem components rather than installing new vendor frameworks."
resource: "https://www.youtube.com/watch?v=zrqy2rulX4M"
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

The speaker presents an open-source architecture for managing AI agent fleets on Kubernetes by leveraging existing ecosystem components rather than installing new vendor frameworks.
The system utilizes Apache Kafka for persistent event logging and state management, KEDA for event-driven autoscaling from zero, and Cloud Events for standardized data encoding.
Custom glue code, specifically an "Event Bridge" and "Event Runner," translates HTTP API requests into Kafka events and executes agents while verifying security signatures to ensure authorized consumption.
A live demonstration illustrates the workflow, showing how the system scales up to process batches of agents, maintains event ordering via Kafka partitions, and provides real-time notifications and audit logs.
The talk concludes by emphasizing that this approach offers robust security, observability, and scalability using battle-tested infrastructure, with all code and specifications available on GitHub for community adaptation.

# Main Points

|   # | Main point                                                                                                                                                           |
| --: | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | The presentation demonstrates building an AI agent management system on Kubernetes using existing ecosystem components rather than installing new vendor frameworks. |
|   2 | The architecture leverages KEDA for event-driven autoscaling, Apache Kafka for persistent event storage, and Cloud Events for standardized event encoding.           |
|   3 | A custom Event Bridge component translates HTTP API requests into Kafka events, allowing agents to be triggered via standard web interfaces.                         |
|   4 | Event Runner components consume events from Kafka, execute AI agents, and monitor their output to create a reverse pipeline of results.                              |
|   5 | The system scales to zero when idle to optimize resource usage, with KEDA managing the cooldown periods to prevent rapid scaling fluctuations.                       |
|   6 | Security is enforced by signing events to verify their source and ensuring agents only consume authorized data from specific Kafka topics.                           |
|   7 | Kafka partitions guarantee event ordering per consumer, which is critical for stateful agents that require sequential processing of inputs.                          |
|   8 | The implementation includes a persistent audit log in Kafka that tracks the full history of agent executions and allows for signature verification.                  |
|   9 | Notifications are sent to external services like NTFY to alert users of agent status, with links to HTML views of the agent's internal event logs.                   |
|  10 | The demo shows running single agents and batches of 100 agents, illustrating how KEDA scales event runners based on the lag in Kafka topics.                         |
|  11 | Agent identity management using SPIRE and SPIFFE is noted as challenging due to the dynamic nature of agent skills and plugins.                                      |
|  12 | The project is open source, implemented in Python, and includes specifications for rebuilding the system in other languages.                                         |
|  13 | Additional projects mentioned include Moka for high-density agent execution and Cortex for monitoring agent egress connections.                                      |
|  14 | The approach emphasizes that Kubernetes already provides the necessary infrastructure for reliable eventing, scaling, and auditing of AI workloads.                  |

# Video

[![Video thumbnail](https://img.youtube.com/vi/zrqy2rulX4M/hqdefault.jpg)](https://www.youtube.com/watch?v=zrqy2rulX4M)

[Watch on YouTube](https://www.youtube.com/watch?v=zrqy2rulX4M)
