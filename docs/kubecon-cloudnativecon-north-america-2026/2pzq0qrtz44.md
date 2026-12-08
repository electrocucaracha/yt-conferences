---
layout: default
title: "How Podium Ships 30% of PRs with Autonomous K8s Coding Agents - Drew Bowman, Podium"
nav_order: 10
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Drew Bowman from Podium describes how his team of three built an autonomous AI agent system in Kubernetes to handle software development tasks, such as fixing bugs and creating pull requests, for t..."
resource: "https://www.youtube.com/watch?v=2Pzq0QrtZ44"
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

Drew Bowman from Podium describes how his team of three built an autonomous AI agent system in Kubernetes to handle software development tasks, such as fixing bugs and creating pull requests, for their small business operating system.
To manage the instability of these agents, the team implemented stateful workspaces with persistent disks to allow sessions to resume after pod failures and separated frequently changing configurations into a separate repository to reduce deployment frequency.
They significantly optimized resource usage by offloading compute-intensive tasks like database access and service builds to shared, remote pods, ensuring that local agent pods did not crash or waste cycles while waiting for results.
To ensure code quality, the system required agents to provide verifiable evidence of their fixes, including passing CI checks and successful tests in shared team environments using tools like Mirror D for traffic routing.
Although Bowman notes he would likely purchase existing agent sandbox solutions today rather than build from scratch, the project successfully delivered tested, high-quality pull requests to developers while maintaining surprisingly low compute costs.

# Main Points

|   # | Main point                                                                                                                                                                                    |
| --: | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | Podium is an AI-powered operating system designed to provide enterprise-level tools to small businesses, enabling them to manage operations and customer interactions efficiently.            |
|   2 | The company developed an autonomous coding agent system to handle bugfixes, telemetry monitoring, and pull request generation around the clock.                                               |
|   3 | The initial architecture involved running Claude Code agents on Kubernetes using Elixir, with a team of three developers building the infrastructure from scratch.                            |
|   4 | To address frequent pod crashes caused by sub-agents, the team implemented persistent disk storage for each session, allowing workloads to resume after failures.                             |
|   5 | Frequently changing components like skills and hooks were moved to a separate repository that is cloned and hot-reloaded on every prompt turn to reduce deployment frequency.                 |
|   6 | A four-hour termination grace period was configured for pods to prevent active workloads from being forcibly terminated during cluster maintenance.                                           |
|   7 | Compute resources were distributed by shimming local commands to use remote dev images and databases, preventing out-of-memory kills on individual pods.                                      |
|   8 | Idle compute was minimized by intercepting tool calls that require waiting, such as CI loops, and scheduling pod wake-ups via cron jobs instead of holding resources.                         |
|   9 | Access to customer production data was controlled through the ORA service, which logs all requests and requires human approval for sensitive data access to ensure compliance.                |
|  10 | The team shifted from individual developer namespaces to shared team environments to improve resource utilization and sustainability.                                                         |
|  11 | Mirror D was adopted to enable local service interception and header-based routing, allowing agents to test specific service instances within shared clusters.                                |
|  12 | The route-to header mechanism propagates through the backend via client libraries, enabling end-to-end testing of changes in deep service dependencies.                                       |
|  13 | Pull requests required verified evidence, including proof that the bug existed before the fix and that the fix resolved it, to prevent untested code from merging.                            |
|  14 | Automated code review bots, including Greptile and a custom Codex bot, were used to validate PRs, though human approval remained mandatory for agent-generated changes.                       |
|  15 | Feedback loops were implemented using webhooks to send review comments back to agents in the same workspace, allowing them to iterate on their work based on specific critiques.              |
|  16 | The system was rolled out to engineering teams, with on-call personnel managing agent-generated PRs and using MCP servers to refine agent skills based on performance.                        |
|  17 | Despite the complexity, the compute costs for running the agent infrastructure were surprisingly low, often under $10,000 per month, though token costs for high-end models were significant. |
|  18 | The speaker concluded that while the internal build was successful, the team is now evaluating external agent sandbox solutions to reduce maintenance overhead.                               |

# Video

[![Video thumbnail](https://img.youtube.com/vi/2Pzq0QrtZ44/hqdefault.jpg)](https://www.youtube.com/watch?v=2Pzq0QrtZ44)

[Watch on YouTube](https://www.youtube.com/watch?v=2Pzq0QrtZ44)
