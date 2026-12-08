---
layout: default
title: "From Laptop to Cluster: The Agentic AI Inner Loop on Kubernetes - Kevin Dubois, IBM"
nav_order: 63
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Kevin Dubois, a developer advocate at IBM and tech lead in the CNCF developer experience tag, presented a session on integrating AI into cloud-native applications using the Java ecosystem."
resource: "https://www.youtube.com/watch?v=KCBdIFOmzEU"
youtube_stats:
  view_count: 0
  like_count: 5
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

Kevin Dubois, a developer advocate at IBM and tech lead in the CNCF developer experience tag, presented a session on integrating AI into cloud-native applications using the Java ecosystem.
He highlighted Gartner’s prediction that over 40% of agentic AI projects may be canceled due to escalating costs, unclear business value, and security risks, arguing that established Java stacks offer a reliable foundation for scaling and securing these applications.
Dubois demonstrated a live racing game where an AI "race director" monitors performance and makes decisions, illustrating the use of Model Context Protocol (MCP) servers and Agent-to-Agent (A2A) protocols as modern alternatives to traditional REST APIs for distributed agentic workflows.
He emphasized the importance of local development loops using Quarkus dev mode to test AI services, manage authentication, and monitor metrics such as token usage and latency before deployment.
The session concluded with best practices for production readiness, including the use of mutual TLS, short-lived tokens, and evaluation frameworks to handle non-deterministic AI behavior, while encouraging developers to leverage existing enterprise infrastructure rather than reinventing deployment and scaling solutions.

# Main Points

|   # | Main point                                                                                                                                             |
| --: | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
|   1 | Gartner predicts over 40% of agentic AI projects will be canceled by next year due to escalating costs, unclear business value, and security risks.    |
|   2 | Java is recommended as a starting point for enterprise AI because it offers known methods for scaling, securing, and operationalizing applications.    |
|   3 | The session demonstrated a wind turbine race game where user taps generate events sent to Kafka and processed by an AI race director.                  |
|   4 | The AI race director monitors the game, dynamically changes themes, and boosts trailing teams based on real-time data analysis.                        |
|   5 | MCP (Model Context Protocol) and A2A (Agent-to-Agent) protocols are described as the new REST for distributed agentic AI architectures.                |
|   6 | MCP servers can be created in Java by annotating standard methods with specific tags to expose them as tools to AI agents.                             |
|   7 | Role-based access control can be applied to MCP tools to restrict administrative actions to authorized users only.                                     |
|   8 | The open-source project Reshaper allows converting existing APIs into MCP servers without writing new code.                                            |
|   9 | A2A enables distributed agents to communicate and scale individually, supporting workflows where a supervisor agent directs specialized sub-agents.    |
|  10 | Quarkus dev mode facilitates local development by allowing on-the-fly code reloading and exposing runtime information as an MCP server.                |
|  11 | Local development environments should include authentication mechanisms to test production-like security behaviors.                                    |
|  12 | Changing AI models can alter application behavior, necessitating the use of evaluation tools like Langfuse or Promptfoo in testing suites.             |
|  13 | Deploying agentic AI applications to production follows standard cloud-native practices, requiring configuration changes for models and keys.          |
|  14 | Health endpoints must verify the availability of sub-agents and MCP servers, not just the main application.                                            |
|  15 | Security best practices include using mutual TLS for communication and short-lived tokens via OIDC providers like Keycloak.                            |
|  16 | Organizations should leverage existing Java ecosystems for deployment, scaling, and performance rather than reinventing these processes in new stacks. |
|  17 | The source code for the demo game and additional agentic AI projects are available on GitHub for further exploration.                                  |

# Video

[![Video thumbnail](https://img.youtube.com/vi/KCBdIFOmzEU/hqdefault.jpg)](https://www.youtube.com/watch?v=KCBdIFOmzEU)

[Watch on YouTube](https://www.youtube.com/watch?v=KCBdIFOmzEU)
