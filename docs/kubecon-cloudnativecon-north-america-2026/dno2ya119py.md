---
layout: default
title: "When Agents Talk to Agents: Scaling A2A on Kubernetes Without Drown... Shriya Chaitanya Kamat Tarcar"
nav_order: 362
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "The speaker, an AI engineer from India, presents a solution for scaling agent-to-agent (A2A) communication on Kubernetes by addressing the quadratic growth of direct connections, which creates sign..."
resource: "https://www.youtube.com/watch?v=DNO2ya119pY"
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

The speaker, an AI engineer from India, presents a solution for scaling agent-to-agent (A2A) communication on Kubernetes by addressing the quadratic growth of direct connections, which creates significant challenges in routing, security, observability, and reliability.
To overcome this "N-squared" trap, the talk introduces an A2A-aware gateway, such as the Linux Foundation’s Agent Gateway, which centralizes traffic management by collapsing the mesh into a hub-and-spoke model.
This approach allows for consistent enforcement of security policies, centralized load balancing, and improved observability through unified logging and tracing, without altering how the agents themselves collaborate.
The presentation demonstrates that this gateway provides a single point of control for retries, timeouts, and visibility into A2A methods and task statuses.
Ultimately, the speaker advises designing the connectivity layer before scaling agents, emphasizing the importance of building on open standards like the Kubernetes Gateway API to manage complex agent interactions effectively.

# Main Points

|   # | Main point                                                                                                                                                                 |
| --: | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | The speaker is an AI engineer from India who previously spoke at KubeCon Europe 2026 and received the Economic Times AI Rising Star Award in 2025.                         |
|   2 | Agent-to-Agent (A2A) is an open protocol under the Linux Foundation that enables agents to discover and communicate with each other.                                       |
|   3 | Direct communication between agents creates a quadratic growth in links, resulting in 15 links for six agents, 1,225 for 50 agents, and nearly 5,000 for 100 agents.       |
|   4 | Scaling agents on Kubernetes introduces challenges in managing security, routing, reliability, and observability across all interactions.                                  |
|   5 | The pattern of service-to-service communication breaking at scale in microservices is being repeated with agent-to-agent communication.                                    |
|   6 | Key challenges include consistent agent discovery, defining security permissions, tracing requests across multiple agents, and handling agent unavailability.              |
|   7 | An A2A-aware gateway, such as the Agent Gateway project built on the Kubernetes Gateway API, is introduced to solve these connectivity issues.                             |
|   8 | Using a shared gateway collapses the communication mesh from N squared to hub-and-spoke, centralizing the management of routing, security, observability, and reliability. |
|   9 | Centralized routing and load balancing are handled at the gateway rather than by individual agents.                                                                        |
|  10 | Security policies are enforced consistently at the gateway level to control which agents can communicate with whom.                                                        |
|  11 | Observability is improved because all A2A traffic passes through a single point where metrics and traces can be collected.                                                 |
|  12 | Retries and timeouts are managed at the gateway, eliminating the need to rebuild these mechanisms in every agent.                                                          |
|  13 | The infrastructure simplification does not change how agents collaborate but streamlines the connectivity layer.                                                           |
|  14 | In a Kubernetes demonstration, Agent A communicates with Agent B through the Agent Gateway, which logs the A2A method, response, and task status.                          |
|  15 | The Agent Gateway provides centralized routing and visibility into agent-to-agent communication beyond simple traffic forwarding.                                          |
|  16 | The first takeaway is to avoid the N squared trap by recognizing that scaling agents requires managing their communication, not just running more pods.                    |
|  17 | The second takeaway is to centralize A2A traffic using an A2A-aware gateway to manage routing, security, observability, and reliability in one place.                      |
|  18 | The third takeaway is to build on open standards such as A2A, the Kubernetes Gateway API, and familiar cloud-native patterns.                                              |
|  19 | The connectivity layer should be designed before scaling agents to hundreds, rather than addressing it after scaling begins.                                               |

# Video

[![Video thumbnail](https://img.youtube.com/vi/DNO2ya119pY/hqdefault.jpg)](https://www.youtube.com/watch?v=DNO2ya119pY)

[Watch on YouTube](https://www.youtube.com/watch?v=DNO2ya119pY)
