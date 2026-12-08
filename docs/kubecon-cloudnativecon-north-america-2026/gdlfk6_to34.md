---
layout: default
title: "Running Secure Agents at Scale - Carlos Sanchez, Adobe"
nav_order: 48
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "A principal scientist at Adobe Experience Manager details the architectural challenges of running thousands of single-tenant AI agents for website import and design modification, noting that standa..."
resource: "https://www.youtube.com/watch?v=gDLFk6_To34"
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

A principal scientist at Adobe Experience Manager details the architectural challenges of running thousands of single-tenant AI agents for site import and design modification, noting that standard Kubernetes approaches are ill-suited for these stateful, resource-intensive workloads.
To address issues such as large image sizes, persistent storage conflicts during rollouts, and the need for strict isolation, the team separated the LLM-driven agent from the Playwright browser automation component, which requires a sandboxed environment to prevent credential exfiltration and state leakage between users.
The team evaluated several sandboxing solutions, including Agent Sandbox, Open Shell, Substrate, and Azure Cars, ultimately selecting Agent Sandbox because its warm pool feature eliminates startup latency for heavy browser images and aligns with their use case of long-running, continuous agent sessions rather than bursty, short-lived tasks.
This implementation utilizes a proxy to manage sandbox claims based on pod labels, ensuring secure, isolated browser instances are assigned to agents without requiring changes to the client-side code, while leveraging Divisor for runtime isolation.
The presentation concludes by advising that the choice of sandboxing technology should depend on the specific agent lifecycle, with Agent Sandbox offering simplicity and performance for sustained workloads, while Substrate provides suspend-and-resume capabilities better suited for highly intermittent, bursty agentic activities.

# Main Points

|   # | Main point                                                                                                                                                                       |
| --: | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | Adobe Experience Manager uses agents to help customers import sites and modify designs via a chat interface with a live preview.                                                 |
|   2 | The system runs thousands of agents, a scale where standard Kubernetes patterns for long-running stateless workloads are insufficient.                                           |
|   3 | Agents require single-tenancy because they handle state, execute code, and access persistent storage, preventing multi-tenant sharing.                                           |
|   4 | Credentials are not stored within agents to prevent exfiltration, and Playwright is used for browser automation to view and interact with sites.                                 |
|   5 | Key challenges include ensuring isolation, managing persistent volume mounting during rollouts, reducing large image sizes, and optimizing resource consumption for idle agents. |
|   6 | Playwright and Chromium are stateful and cannot be shared across users, necessitating sandboxed instances to prevent cross-user data leakage.                                    |
|   7 | The architecture separates the LLM agent pod from the Playwright browser to avoid penalizing agent startup time with browser initialization.                                     |
|   8 | A Playwright proxy mediates between agents and sandboxes, using pod labels to assign or reuse specific browser instances securely.                                               |
|   9 | The team evaluated several sandboxing options including Agent Sandbox, Open Shell, Substrate, Azure Cars, and Isola.                                                             |
|  10 | Agent Sandbox was selected for its simplicity and warm pool feature, which pre-loads browser instances to achieve near-zero startup latency.                                     |
|  11 | Substrate offers suspend and resume capabilities for bursty workloads but adds complexity that was unnecessary for Adobe's long-running session use case.                        |
|  12 | Open Shell builds on Agent Sandbox to add policy enforcement, DNS management, and credential injection via a supervisor pod.                                                     |
|  13 | Azure Cars creates dedicated namespaces per agent and is oriented toward personal agents, while Isola provides runtime isolation.                                                |
|  14 | The implementation uses a warm pool of three pre-started browser sandboxes to ensure rapid assignment when agents request browser access.                                        |
|  15 | Security is maintained by trusting Kubernetes pod labels rather than client requests, as agents lack direct access to the Kubernetes API.                                        |
|  16 | The client-side code requires no changes, as it simply connects to the remote Playwright instance managed by the proxy.                                                          |
|  17 | The choice of sandboxing solution depends on agent lifecycle, with Agent Sandbox suiting long-running tasks and Substrate suiting bursty, short-duration workloads.              |
|  18 | Divisor is the preferred runtime for isolation, though Kata containers are also supported by the evaluated platforms.                                                            |
|  19 | The project code and evaluation results for different sandbox implementations are available in a public repository for community feedback.                                       |

# Video

[![Video thumbnail](https://img.youtube.com/vi/gDLFk6_To34/hqdefault.jpg)](https://www.youtube.com/watch?v=gDLFk6_To34)

[Watch on YouTube](https://www.youtube.com/watch?v=gDLFk6_To34)
