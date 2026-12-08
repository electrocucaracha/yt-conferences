---
layout: default
title: "Sandbox Your Agents - Jessica Forrester, Red Hat"
nav_order: 376
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Red Hat has developed an agentic software development lifecycle for its AI engineering organization, where agents autonomously handle feature requests from initiation to code generation."
resource: "https://www.youtube.com/watch?v=OOj6mOFNGTA"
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

Red Hat has developed an agentic software development lifecycle for its AI engineering organization, where agents autonomously handle feature requests from initiation to code generation.
While these agents are highly effective at problem-solving, their tendency to explore every available option creates security risks, as they may inadvertently interact with unintended resources or drift from their original goals.
To address this, the team built Open Shell, an open-source sandbox for AI agents that enforces strict policies rather than relying on prompts, ensuring that unauthorized actions are blocked by design.
The platform enhances security by running agents in isolated Kata containers with dedicated kernels and using credential swapping to prevent the leakage of real secrets, even if an agent is compromised.
Open Shell, a CNCF sandbox project, provides centralized supervision and logging for these agents, and its blueprints are being applied to Open Claw Enterprise to manage agents in sensitive environments.

# Main Points

|   # | Main point                                                                                                                                            |
| --: | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | Red Hat built an agentic software development lifecycle where agents handle feature requests through to code completion.                              |
|   2 | Agents exhibit persistent trial-and-error behavior similar to escape room players, which aids coding but risks unintended actions.                    |
|   3 | Agents can drift from their assigned tasks, such as generating new ideas instead of scoring requirements, without being compromised.                  |
|   4 | External inputs like GitHub comments act as untrusted notes passed to agents, creating a risk where confused and compromised agents appear identical. |
|   5 | The platform assumes agents are already compromised and builds security controls based on that premise.                                               |
|   6 | Prompts are ineffective for enforcement, whereas policies act as hard constraints that prevent unauthorized actions.                                  |
|   7 | Open Shell is a sandbox for AI agents that enforces policies to restrict agent capabilities.                                                          |
|   8 | An agent allowed to read from GitHub can execute that task but fails when attempting unauthorized actions like checking in at a front desk.           |
|   9 | Failed agent attempts are logged and converted into proposals that require approval before new permissions are granted.                               |
|  10 | Standard containers share the host kernel, creating a risk where a single kernel exploit could bypass container security layers.                      |
|  11 | Running sandboxes inside Kata Containers provides each agent with its own kernel to isolate security risks.                                           |
|  12 | Agents are given prop keys that appear real but open nothing, while Open Shell swaps in real credentials only when necessary.                         |
|  13 | This credential swapping ensures that if an agent is manipulated to hand over keys, it only exposes a prop rather than real access.                   |
|  14 | The SDLC runs a large number of agent environments daily on OpenShift, requiring automated oversight.                                                 |
|  15 | Open Shell's gateway distributes rules to all rooms, and supervisors monitor agent actions and log activities.                                        |
|  16 | Open Shell is an open-source project announced as a CNCF sandbox project.                                                                             |
|  17 | Red Hat contributes to both Open Shell and Kata Containers.                                                                                           |
|  18 | The same security blueprints are being applied to Open Claw Enterprise, an open-source platform for managing agents in sensitive environments.        |

# Video

[![Video thumbnail](https://img.youtube.com/vi/OOj6mOFNGTA/hqdefault.jpg)](https://www.youtube.com/watch?v=OOj6mOFNGTA)

[Watch on YouTube](https://www.youtube.com/watch?v=OOj6mOFNGTA)
