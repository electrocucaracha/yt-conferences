---
layout: default
title: "No RAG, No Regrets: Letting an LLM Drive 30 EKS Clusters in Production - Trevor Linton, Mastercard"
nav_order: 50
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Trevor Linton, a VP of Software Engineering at Mastercard, presents a case study on how his team reclaimed 25% of engineering capacity by deploying AI agents to automate infrastructure upgrades wit..."
resource: "https://www.youtube.com/watch?v=gof8A60QHC4"
youtube_stats:
  view_count: 0
  like_count: 4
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

Trevor Linton, a VP of Software Engineering at Mastercard, presents a case study on how his team reclaimed 25% of engineering capacity by deploying AI agents to automate infrastructure upgrades without relying on traditional security risks like shell access, RAG, or MCP servers.
Addressing the challenge of rapidly increasing vulnerabilities and strict PCI compliance deadlines, the team developed a secure agent harness called "Computer" using Claude 4.7, which operates in production environments by strictly limiting agent rights to fetching sites, sending emails, and submitting merge requests.
To manage large datasets and costs effectively, the system replaces RAG with "projections"—a SQL-like interface for filtering and aggregating tool results—and utilizes function signatures instead of full schemas to reduce token usage from 350,000 to 10,000.
This architecture allows the agent to handle the entire upgrade lifecycle, including reading release notes, checking compatibility, and monitoring pipeline jobs for feedback, while humans retain control through mandatory merge request and change management approvals.
Although the system has experienced minor failures related to instruction interpretation and version mismatches, it successfully resolves critical and high vulnerabilities, demonstrating that secure, cost-effective agentic automation is achievable by prioritizing transparency and strict permission boundaries over broad execution capabilities.

# Main Points

|   # | Main point                                                                                                                                                                                                                            |
| --: | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | Trevor Linton, VP of Software Engineering at Mastercard, presented a case study on using AI agents to reclaim 25% of engineering capacity for infrastructure upgrades.                                                                |
|   2 | The initiative addressed the gap between AI code generation speed and the broader time spent on non-coding tasks like infrastructure maintenance and vulnerability remediation.                                                       |
|   3 | Mastercard faces strict PCI compliance requirements that mandate aggressive and consistent resolution of critical and high-severity vulnerabilities.                                                                                  |
|   4 | Traditional AI agents and code assistants failed to unlock significant capacity because they could not safely handle the full scope of infrastructure upgrade workflows.                                                              |
|   5 | The team identified four major infrastructure challenges for agents: handling large time-sensitive data, enforcing strict cost budgets, supporting session resumption and queue locking, and ensuring security without shell access.  |
|   6 | A custom agent harness named "Computer" was built using Claude 4.7 and deployed as a Node.js application in Kubernetes to adhere to standard SDLC and security governance.                                                            |
|   7 | The system uses PostgreSQL for state management, enabling session resumption and queue locking to prevent duplicate task execution across multiple agent instances.                                                                   |
|   8 | The agent operates in production environments with read-only access to systems like AWS, Datadog, Jira, and GitLab, avoiding the need for RAG, shell access, or MCP servers.                                                          |
|   9 | Security is enforced by limiting agent write capabilities to fetching sites, sending emails, and submitting merge requests, ensuring human approval for all changes.                                                                  |
|  10 | The agent successfully upgrades 25 infrastructure systems weekly, with one example showing a Cert Manager update deployed to production within eight hours of release.                                                                |
|  11 | The agent handles the entire upgrade lifecycle, including reading release notes, checking compatibility, submitting merge requests, monitoring rollouts, and filing change management tickets.                                        |
|  12 | Human-in-the-loop controls are maintained through mandatory approvals for merge requests and change management requests, while the agent manages the technical execution.                                                             |
|  13 | The agent loop was redesigned to use functions instead of shell commands and MCP servers, reducing system prompt tokens from 350,000 to 10,000 by leveraging pre-trained knowledge of public API signatures.                          |
|  14 | Projections were implemented as a SQL-like interface over tool results to filter, aggregate, and group data, preventing context overflow and eliminating the need for disk writes or shell parsing.                                   |
|  15 | Cost controls include hard token budgets and maximum iteration limits per task, with usage reported in final summaries to ensure financial predictability.                                                                            |
|  16 | RAG was rejected for infrastructure data due to its inability to handle counts, multi-step queries, and real-time streaming data, whereas projections efficiently reduced 40MB of data to 800 bytes of aggregated results.            |
|  17 | MCP servers were avoided to reduce costs associated with tool discovery loops and to maintain transparency, as function-based tools allow security teams to clearly audit agent capabilities.                                         |
|  18 | Failure modes included agents assuming uniform versions across regions, missing Helm repository changes, and deploying before Docker images were published, though most errors stemmed from instruction gaps rather than agent logic. |
|  19 | Cultural challenges involved staff discomfort with the rapid pace of automated changes, requiring a deliberate push to maintain speed to build trust in the process.                                                                  |
|  20 | Future enhancements include enabling agents to collaborate, improve their own instructions via merge requests, and expand into project management and library upgrades.                                                               |
|  21 | The project was built during innovation time and is nearing open-source release, with prompts available to help others build similar agentic systems.                                                                                 |

# Video

[![Video thumbnail](https://img.youtube.com/vi/gof8A60QHC4/hqdefault.jpg)](https://www.youtube.com/watch?v=gof8A60QHC4)

[Watch on YouTube](https://www.youtube.com/watch?v=gof8A60QHC4)
