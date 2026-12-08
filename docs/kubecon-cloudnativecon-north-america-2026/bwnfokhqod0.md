---
layout: default
title: "MCP Was the Easy Half, The Rest Was a Skill Issue - Isala Piyarisi & Lakmal Warusawithana, WSO2"
nav_order: 342
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Lakmal Warana from W2 presented the team’s experience onboarding AI agents to Open Core, an internal developer platform built on Kubernetes."
resource: "https://www.youtube.com/watch?v=bwnfOKHqOD0"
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

Lakmal Warana from W2 presented the team’s experience onboarding AI agents to Open Core, an internal developer platform built on Kubernetes.
Initially, the team relied solely on Model Context Protocol (MCP) servers to allow agents to interact with the control and observability planes, which successfully executed tasks but exhibited inconsistent behavior, such as unnecessary tool calls, broken loops, and suboptimal execution paths.
To address these inefficiencies, the team introduced "agent skills," which are structured folders containing Markdown files that provide context, definitions, and step-by-step recipes to guide agents toward optimal workflows.
The presentation highlighted that effective skills should be concise, focused on specific user personas and use cases, and written with the mindset of onboarding a new human teammate, thereby avoiding the performance degradation caused by loading excessive documentation or redundant API references.
Finally, Warana emphasized that skills must be treated as code, requiring continuous updates through CI/CD pipelines to align with evolving platform APIs, and recommended starting with MCP servers before introducing skills only when agents demonstrate inconsistent or non-optimal behavior.

# Main Points

|   # | Main point                                                                                                                                                                    |
| --: | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | Open Query is an internal developer platform built on Kubernetes designed to increase developer velocity by simplifying application deployment and management.                |
|   2 | The team initially used MCP servers to allow AI agents to interact with the platform's control plane and observability features on behalf of human users.                     |
|   3 | Although MCP servers produced correct results, agents exhibited inconsistent behavior, including unnecessary tool calls, broken loops, and suboptimal execution paths.        |
|   4 | The team identified that simply listing tools does not teach agents how to perform tasks optimally, leading to the development of agent skills to provide structured context. |
|   5 | Agent skills are implemented as folders containing Markdown files, with a main skill.md file and reference documents loaded on demand to minimize token usage.                |
|   6 | The skill structure prioritizes metadata and descriptions that closely match user intent, ensuring only relevant context is loaded into the agent's memory.                   |
|   7 | Skills include specific instructions for prerequisites, such as verifying MCP server connectivity, and define platform-specific nouns to ensure correct API usage.            |
|   8 | The team adopted a strategy of creating separate skills for different user personas, such as developers and platform engineers, to maintain focus and ease of management.     |
|   9 | Early attempts to use documentation or API references as skills diluted agent performance or duplicated existing tool information, proving ineffective.                       |
|  10 | Effective skill writing involves providing direct decision-making instructions, mandatory steps, and recovery protocols rather than general guidance or edge cases.           |
|  11 | Agents were instructed to trust the live state of the platform over their internal memory to avoid conflicts caused by concurrent changes from other users.                   |
|  12 | The team found that removing unnecessary content, such as product positioning and redundant API details, significantly improved agent productivity and behavior.              |
|  13 | Skills must be treated as code and integrated into the CI/CD pipeline to ensure they are updated whenever APIs, tools, or platform features change.                           |
|  14 | The recommended approach is to start with MCP servers and only introduce skills if agents consistently take different paths or fail to execute tasks optimally.               |
|  15 | Writing skills should mimic the process of onboarding a new team member, focusing on clear, minimal, and actionable instructions for repeatable tasks.                        |

# Video

[![Video thumbnail](https://img.youtube.com/vi/bwnfOKHqOD0/hqdefault.jpg)](https://www.youtube.com/watch?v=bwnfOKHqOD0)

[Watch on YouTube](https://www.youtube.com/watch?v=bwnfOKHqOD0)
