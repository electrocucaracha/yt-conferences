---
layout: default
title: "From Platform Catalog to Conversational... Eduardo Munari, Stone & Fabiano Amaral, Stone Payments"
nav_order: 336
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Eduardo and Fabiano from Stone presented how they integrated AI into their internal developer platform, Caravel, to abstract infrastructure complexity and accelerate development."
resource: "https://www.youtube.com/watch?v=WNGI4BZtPVg"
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

Eduardo and Fabiano from Stone presented how they integrated AI into their internal developer platform, Caravel, to abstract infrastructure complexity and accelerate development.
By treating AI agents, skills, and MCP services as standard platform components, they launched "AI Hub" and the "Vella" platform to centralize governance, security, and cost control while enabling organic adoption among both technical and non-technical users.
Vella serves as a conversational interface for feature development, incident troubleshooting, and secure app creation within the company’s VPN, significantly reducing the risk of data breaches associated with shadow AI.
Additionally, they introduced "Armada," an agentic framework for automated code review and development that operates on isolated Kubernetes jobs, achieving high adoption rates through organic usage rather than top-down enforcement.
The team highlighted that leveraging open-weight models and a tiered executor for routing tasks to the appropriate LLMs resulted in an 88% reduction in weekly costs, demonstrating that effective AI platform engineering requires balancing user flexibility with robust governance and standardized infrastructure.

# Main Points

|   # | Main point                                                                                                                                                                         |
| --: | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | Stone is a major Brazilian financial company processing $142 billion in Q2 with 5 million active customers and over 1,600 tech employees.                                          |
|   2 | Caravel is Stone's internal developer platform, designed to abstract infrastructure complexity and standardize the software development lifecycle for developers.                  |
|   3 | The platform supports over 2,400 active users monthly and manages more than 2,000 applications and 5,000 active repositories.                                                      |
|   4 | Integrating AI into Caravel increased weekly active users from 500 to over 2,000, including non-technical staff using AI tools.                                                    |
|   5 | Caravel reduces operational risk, enforces working standards, and accelerates development by making the right way the easiest way.                                                 |
|   6 | Infrastructure provisioning times were reduced significantly, with API gateway route creation dropping from three business days to one minute.                                     |
|   7 | Running workloads on Caravel reduces compute costs by an average of 20% compared to running outside the platform due to standardization.                                           |
|   8 | The platform includes built-in security features such as access control, secret management, and automated canary deployments with automatic rollback.                              |
|   9 | AI agents are treated as new users of the platform, interacting via MCPs, which requires standardization, security, and reuse similar to traditional applications.                 |
|  10 | AI Hub was created to organize and manage agents, skills, and MCP services, featuring a catalogue for discovery and reuse.                                                         |
|  11 | AI Hub includes over 35 configured MCPs and 90 agents, with a focus on centralizing security, cost control, and flexibility through AI and MCP gateways.                           |
|  12 | Vella is an AI platform integrated into Caravel, serving as the main page and providing a natural language chat interface for all users.                                           |
|  13 | Vella supports feature development, app and infrastructure configuration, incident troubleshooting, and app creation through conversational interactions.                          |
|  14 | A progressive web app was built for Vella to allow non-technical users to access the platform easily without dealing with technical browser constraints.                           |
|  15 | Vella includes a connection manager that allows users to toggle recommended MCP servers to sharpen context and improve cost efficiency.                                            |
|  16 | The "Vella anywhere" feature enables CLI access to all agents and MCPs, catering to technical users who prefer terminal-based workflows.                                           |
|  17 | MCP profiles allow users to create custom sets of MCPs to avoid context bloat and tailor conversations to specific tasks like development or observability.                        |
|  18 | Multi-agent orchestration allows users to create teams of agents, with Vella acting as the orchestrator to route tasks to specialized agents.                                      |
|  19 | A tiered executor automatically routes tasks to the appropriate model based on intention and conversation size, optimizing for the right model rather than just cost.              |
|  20 | Using open-weight models reduced weekly AI costs by 88% and cost per million tokens by 86% while maintaining quality, verified through user feedback.                              |
|  21 | Over 3,000 static applications and reports were created via Vella and published within the company VPN, preventing potential data breaches.                                        |
|  22 | Armada is an agentic framework for code development and review, starting with four agents: one coder and three reviewers for business rules, security, and failure scenarios.      |
|  23 | Armada uses Temporal for orchestration and runs agents as isolated Kubernetes jobs in ephemeral environments to ensure isolation.                                                  |
|  24 | Armada has processed over 4,000 reviews, nearly 2,000 fixes, and more than 6,000 pull requests, with organic adoption by production teams.                                         |
|  25 | The platform team grew from three to four members, with the AI platform launched by end of June after starting in March.                                                           |
|  26 | Stone uses Crossplane to maintain a provider-agnostic infrastructure, abstracting complexity across multiple cloud providers like AWS, Google, and Microsoft.                      |
|  27 | The platform follows a composable approach where teams build applications by adding components like databases and security rules, with approvals managed by senior engineers.      |
|  28 | Complex application architectures are managed by teams using platform-provided tools, with the platform team offering support for specific needs not covered by standard features. |
|  29 | The transition from Terraform to Crossplane involved observing existing resources before enabling Crossplane management, rather than using a Terraform provider.                   |
|  30 | Key advice includes starting with a solid platform foundation, understanding user needs for both chat and CLI interfaces, and implementing governance to enable safe innovation.   |

# Video

[![Video thumbnail](https://img.youtube.com/vi/WNGI4BZtPVg/hqdefault.jpg)](https://www.youtube.com/watch?v=WNGI4BZtPVg)

[Watch on YouTube](https://www.youtube.com/watch?v=WNGI4BZtPVg)
