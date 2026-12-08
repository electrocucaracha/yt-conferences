---
layout: default
title: "Agents on the Platform: Four Perspectives on... Kasper B., Juraci P., Joseph S., Jed S. & Alexa G."
nav_order: 185
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "This panel discussion, moderated by Casper from Atea, explores the practical challenges of running AI agents on cloud-native platforms, focusing on security, observability, and infrastructure matur..."
resource: "https://www.youtube.com/watch?v=oWFO88oAHOY"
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

This panel discussion, moderated by Casper from Atea, explores the practical challenges of running AI agents on cloud-native platforms, focusing on security, observability, and infrastructure maturity.
The speakers emphasize that while agent runtimes are becoming commoditized, platform teams must carefully evaluate whether to build custom solutions or leverage upstream projects, particularly regarding identity management and sandboxing.
Security experts argue that traditional container isolation is insufficient for non-deterministic agents, advocating for micro-VMs, granular object capabilities, and strict network policies to prevent unauthorized actions.
From an observability standpoint, the panel highlights the critical need for deep, code-level instrumentation and standardized OpenTelemetry GenAI semantics to trace complex, multi-turn agent interactions, as external HTTP signals are no longer sufficient to verify success.
Finally, the group advises practitioners to avoid rushing into production; instead, they should invest time in understanding the underlying stack, utilize tracing as a foundational tool, and engage with community projects to navigate the rapidly evolving landscape of agent infrastructure.

# Main Points

|   # | Main point                                                                                                                                                                                           |
| --: | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | Agent runtimes are becoming commoditized, so platform teams should evaluate specific requirements like regulated environments or file system capabilities before deciding to build custom solutions. |
|   2 | Ownership of agent infrastructure is shifting beyond just platform teams, requiring collaboration across security, observability, and inference layers to manage the full agent lifecycle.           |
|   3 | Traditional container security is insufficient for agents, which should be treated as adversarial workloads due to their non-deterministic nature and potential for privilege escalation.            |
|   4 | Strong sandboxing using micro VMs rather than standard containers is recommended to isolate agents and prevent them from accessing resources outside their intended scope.                           |
|   5 | Identity management must move away from ambient authority tokens toward granular object capabilities, where authentication is brokered externally to limit agent access.                             |
|   6 | Observability is critical for verifying agent success, as standard HTTP 200 responses do not guarantee that the agent performed the correct task or used cached resources efficiently.               |
|   7 | Instrumentation must occur at the code level to capture business logic and internal agent actions, similar to the need for deep tracing in microservices architectures.                              |
|   8 | Standardizing on OpenTelemetry and GenAI semantic conventions is essential for consistent tracing, though the rapid evolution of protocols like MCP makes stabilization challenging.                 |
|   9 | Context propagation standards are already established, allowing new agent tools to integrate seamlessly without reinventing tracing mechanisms.                                                      |
|  10 | Platform engineers should avoid rushing to build complex solutions and instead focus on understanding the underlying stack, such as inference routing and GPU caching, from first principles.        |
|  11 | Practical experience through pet projects is recommended for learning how to manage agent workloads, tracing, and security controls before deploying to production.                                  |
|  12 | Getting started in production for agentic workloads is more complex than traditional inference due to the need for distributed systems and efficient routing to maintain cache hits.                 |

# Video

[![Video thumbnail](https://img.youtube.com/vi/oWFO88oAHOY/hqdefault.jpg)](https://www.youtube.com/watch?v=oWFO88oAHOY)

[Watch on YouTube](https://www.youtube.com/watch?v=oWFO88oAHOY)
