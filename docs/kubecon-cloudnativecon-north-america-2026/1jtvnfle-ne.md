---
layout: default
title: "The Harness Is the New Runtime - Idit Levine & Keith Babo, Solo.io"
nav_order: 375
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "The evolution of application architecture from monoliths to microservices has now introduced agentic applications, necessitating new infrastructure components to support their unique requirements."
resource: "https://www.youtube.com/watch?v=1JTVNfLe-nE"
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

The evolution of application architecture from monoliths to microservices has now introduced agentic applications, necessitating new infrastructure components to support their unique requirements.
Unlike previous agents, modern agentic systems like Arnes operate entirely within the file system and possess write capabilities, creating significant security risks that cannot be effectively managed by relying on end user prompts.
To address these vulnerabilities, the proposed solution involves isolating agents within sandboxes to contain potential malicious actions and routing all traffic through an agent gateway that enforces agentic protocols such as MCP and A2A.
These two components form the foundational building blocks known as actors, which are currently deployed at scale across millions of developer laptops via harnesses like Cloud Code and Visual Studio Code.
To extend governance and control to these local environments, the open-source agent desktop project was created to integrate sandbox and gateway capabilities directly onto the desktop where these actors operate.

# Main Points

|   # | Main point                                                                                                                                                         |
| --: | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
|   1 | Application architecture has evolved from monolithic systems to microservices and now to agentic applications.                                                     |
|   2 | Infrastructure has historically adapted to support these application types, such as using virtual machines for monoliths and containers for microservices.         |
|   3 | A key question is whether current infrastructure is sufficient for agentic applications or if new components are required.                                         |
|   4 | The Arnes agent operates as an open shell that derives functionality from plugins, tools, skills, models, and prompts.                                             |
|   5 | A defining characteristic of the Arnes agent is that all necessary data resides in the local file system rather than relying on remote database API calls.         |
|   6 | Agents possess both read and write skills, introducing significant complexity in management and maintenance compared to read-only operations.                      |
|   7 | Current security approaches often rely on prompting end users for approval, which is ineffective because most users blindly accept prompts.                        |
|   8 | Delegating security responsibilities to end users is problematic for platform engineering teams and CISOs who must ensure system integrity.                        |
|   9 | A proposed solution involves placing agents inside a sandbox to provide an isolated file system, preventing malicious actions from affecting the broader system.   |
|  10 | All traffic entering and exiting the sandbox must pass through an enforcement point known as the agent gateway.                                                    |
|  11 | The agent gateway serves as the data plane for agentic traffic and supports protocols such as self-hosted inference, MCP, A2A, and LLM consumption.                |
|  12 | The agent gateway is a production-ready tool with a community of over 600 contributors and 160 organizations.                                                      |
|  13 | The combination of a sandbox and a gateway forms a new infrastructure building block referred to as an actor.                                                      |
|  14 | Actors currently run on laptops via agent harnesses like Cloud Code, Codex, and Visual Studio Code.                                                                |
|  15 | Each session in a harness history represents an actor, resulting in millions of actors connected to production data and APIs.                                      |
|  16 | The open source agent desktop project aims to extend governance controls, including sandboxes and gateways, to the desktop environment where these actors operate. |

# Video

[![Video thumbnail](https://img.youtube.com/vi/1JTVNfLe-nE/hqdefault.jpg)](https://www.youtube.com/watch?v=1JTVNfLe-nE)

[Watch on YouTube](https://www.youtube.com/watch?v=1JTVNfLe-nE)
