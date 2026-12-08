---
layout: default
title: "Ask Your Platform: Putting AI to Work Where the... Anton Alexander & Scott Adams, Independent"
nav_order: 222
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "At KubeCon, platform engineers Anton and Scott presented a strategy for integrating AI into existing Kubernetes workflows to resolve common support bottlenecks, such as application developers recei..."
resource: "https://www.youtube.com/watch?v=F4Rpy2ewJlE"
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

At KubeCon, platform engineers Anton and Scott presented a strategy for integrating AI into existing Kubernetes workflows to resolve common support bottlenecks, such as application developers receiving 503 errors without clear diagnostics.
Their core philosophy is to embed AI agents directly into tools users already rely on, such as internal developer portals and kubectl, rather than creating new standalone AI products.
For application developers, an AI agent within the developer portal can query the Kubernetes API server to identify issues like incorrect pod selectors, providing immediate, self-service answers while strictly preserving the user’s existing access permissions.
For platform engineers, the team developed a read-only CLI wrapper around kubectl that allows AI coding agents to safely execute diagnostic commands, and they utilized Netshoot pods to investigate node-level issues that the Kubernetes API cannot address.
Additionally, they implemented a historical data system using ClickHouse to track past cluster states, enabling AI agents to answer questions about previous configurations and changes that are no longer visible in the live cluster.
The speakers emphasized that deterministic tools and wrappers are more reliable than probabilistic prompts, ensuring safety by preventing arbitrary command execution and restricting access to sensitive data like secrets.
This approach not only accelerates troubleshooting but also educates users on best practices, ultimately reducing the volume of support tickets and improving the overall efficiency of platform engineering teams.

# Main Points

|   # | Main point                                                                                                                                                               |
| --: | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
|   1 | The session addresses the gap between having Kubernetes tools and getting fast answers to operational questions.                                                         |
|   2 | The core strategy is to embed AI agents into existing interfaces where users already ask questions, rather than building new AI products.                                |
|   3 | For application developers, an AI agent is integrated into the internal developer portal to answer workload questions.                                                   |
|   4 | The agent connects to the Kubernetes API server via custom connectors or MCP servers while preserving the user's identity and permissions.                               |
|   5 | In a demo, the agent identified a 503 error caused by a mismatch between pod labels and service selectors, providing a one-line fix.                                     |
|   6 | For platform engineers, AI coding agents are used with a wrapper CLI that restricts kubectl commands to read-only operations.                                            |
|   7 | Security is enforced through permission rules that deny arbitrary command execution and allowlist only the safe wrapper CLI.                                             |
|   8 | Instructions, wrapper CLIs, and permission rules are stored in a shared repository to ensure consistent guardrails across the team.                                      |
|   9 | To answer questions about the node OS layer, the agent uses a wrapper to schedule Netshoot pods, execute commands, and retrieve results.                                 |
|  10 | Historical data challenges are addressed by building a system that watches the Kubernetes API server and stores object history in a ClickHouse database.                 |
|  11 | This historical database allows AI agents to query past states using SQL, such as checking if a config map changed or which nodes ran a specific image.                  |
|  12 | Using existing tools with AI wrappers is more effective than starting with an AI product and searching for problems to solve.                                            |
|  13 | Deterministic tools and wrappers are preferred over probabilistic prompts to ensure reliability and safety in agentic workflows.                                         |
|  14 | Human-in-the-loop verification remains essential to validate AI outputs and maintain safety in production environments.                                                  |
|  15 | A shared team context model can store previous answers to reduce token usage and accelerate response times for recurring questions.                                      |
|  16 | AI agents can complement visual tools like Grafana by analyzing metrics and linking to relevant dashboards for human review.                                             |
|  17 | Deployment of these agents as Markdown files and shell scripts in a Git repository leverages existing developer access and avoids complex production access issues.      |
|  18 | Secret protection is achieved by denying read access to secrets in RBAC roles and hashing secret values in historical databases to detect changes without exposing data. |
|  19 | The wrapper CLI acts as a proxy that intercepts kubectl commands, allowing safe operations while denying dangerous ones like exec.                                       |

# Video

[![Video thumbnail](https://img.youtube.com/vi/F4Rpy2ewJlE/hqdefault.jpg)](https://www.youtube.com/watch?v=F4Rpy2ewJlE)

[Watch on YouTube](https://www.youtube.com/watch?v=F4Rpy2ewJlE)
