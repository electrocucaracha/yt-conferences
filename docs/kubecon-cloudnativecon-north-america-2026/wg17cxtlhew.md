---
layout: default
title: "Verticalizing Platform Intelligence for... William Rizzo, Mirantis & Kasper Borg Nissen, Dash0"
nav_order: 117
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: Casper and William present a framework for governing AI agents in regulated environments by shifting security controls from the agent’s internal logic to the platform infrastructure.
resource: "https://www.youtube.com/watch?v=wG17CxTlHEw"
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

Casper and William present a framework for governing AI agents in regulated environments by shifting security controls from the agent’s internal logic to the platform infrastructure.
They argue that relying on system prompts for compliance is insufficient and dangerous, advocating instead for a "Safe Operating Model" that enforces identity, reachability, and capability limits through platform-level tools.
The speakers demonstrate this approach using a demo called North Star Insurance, which utilizes CNCF projects like SPIFFE for identity, Linkerd for network control, and an Agent Gateway to enforce hard ceilings on financial transactions.
By integrating OpenTelemetry, the system captures comprehensive evidence of every decision, including human-in-the-loop approvals and policy checks, creating a tamper-proof audit trail.
This architecture allows organizations to dynamically adjust agent autonomy via feature flags while ensuring that all actions are traceable, compliant, and bounded by strict platform policies.

# Main Points

|   # | Main point                                                                                                                                                                                             |
| --: | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
|   1 | In regulated industries, AI agents must be treated as non-deterministic workloads that require strict platform-level controls rather than reliance on internal agent guardrails.                       |
|   2 | The core challenge is managing the accumulation of agent authority over time, where small permission changes can lead to significant security risks and compliance failures.                           |
|   3 | A proposed "Safe Operating Model" defines rings of control: Identity, Reach, Capability, and Evidence, ensuring agents operate within verified boundaries.                                             |
|   4 | Agent identity should be managed using SPIFFE-validated identities (SVIDs) to avoid storing passwords or secrets in clusters, providing a temporary or permanent passport for the agent.               |
|   5 | Network reachability must be controlled via service meshes like Linkerd to ensure agents only communicate with approved endpoints and tools.                                                           |
|   6 | Access to tools and models should be funneled through an Agent Gateway, which enforces hard ceilings (e.g., payment limits) and policy decisions before execution.                                     |
|   7 | Autonomy levels should be treated as platform settings controlled by feature flags, allowing organizations to toggle between human-in-the-loop approval and autonomous action based on risk tolerance. |
|   8 | Policy admission controllers like Caverno are essential to prevent agents from modifying their own permissions or executing forbidden operations within the Kubernetes cluster.                        |
|   9 | OpenTelemetry is used to capture comprehensive evidence, including GenAI input/output messages, tool executions, and custom decision spans, creating a complete audit trail.                           |
|  10 | Context propagation is critical for new protocols like MCP and A2A (Agent-to-Agent) to ensure that trace parents are correctly passed through tool calls and inter-agent communications.               |
|  11 | Agent evaluations can be performed by analyzing telemetry data to verify that the agent's actions align with expected outcomes, providing proof of compliance for auditors.                            |
|  12 | Correlating agent identities with human identities remains a gap in current standards like the Agent Card, requiring platform-specific implementations to link actions to responsible users.           |
|  13 | Organizations should not rely solely on system prompts for compliance, as agents may find unintended paths to succeed; instead, boundaries must be enforced at the platform infrastructure level.      |

# Video

[![Video thumbnail](https://img.youtube.com/vi/wG17CxTlHEw/hqdefault.jpg)](https://www.youtube.com/watch?v=wG17CxTlHEw)

[Watch on YouTube](https://www.youtube.com/watch?v=wG17CxTlHEw)
