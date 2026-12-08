---
layout: default
title: "Fireside Chat: Future of Kubernetes and Agents with Tim Hockin and Kelsey Hightower"
nav_order: 354
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "At a KubeCon panel, Kelsey Hightower and Tim Hawkin discussed the evolution of Kubernetes to support the emerging workload type of AI agents, introducing a new project called Agent Substrate."
resource: "https://www.youtube.com/watch?v=f3HsQwhIAnE"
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

At a KubeCon panel, Kelsey Hightower and Tim Hawkin discussed the evolution of Kubernetes to support the emerging workload type of AI agents, introducing a new project called Agent Substrate.
They explained that agents differ from traditional workloads because they are untrusted, often idle, and single-tenant, which creates inefficiencies and security risks when run on standard Kubernetes clusters.
Agent Substrate addresses these challenges by providing a secure-by-default sandboxing environment, efficient resource management for intermittent activity, and robust identity and policy enforcement mechanisms.
Hightower advised that while agents offer flexibility, they should not replace deterministic scripts for simple tasks, emphasizing the need to clearly define the problem before adopting agentic solutions.
The panel also addressed enterprise concerns, suggesting that organizations can either distribute substrate across teams or centralize control, and highlighted ongoing efforts to improve identity federation and permission scoping to ensure agents act securely on behalf of users.

# Main Points

|   # | Main point                                                                                                                                                                                                                          |
| --: | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | Agents are defined as software with unstructured input and independent decision-making capabilities, offering more flexibility than traditional shell scripts but requiring careful boundary setting to prevent unintended actions. |
|   2 | Agent Substrate is a project built on Kubernetes designed to address the specific challenges of running AI agents, which are considered untrusted, idle for most of their lifetime, and single-tenant.                              |
|   3 | Running agents directly on standard Kubernetes infrastructure leads to poor user experience due to slow startup times and low resource utilization, as agents often sleep between interactive loops.                                |
|   4 | The project aims to solve startup latency and resource efficiency issues by creating a specialized platform that allows agents to spin up and down rapidly without wasting cluster resources.                                       |
|   5 | Kubernetes is viewed as a platform for building platforms, and Agent Substrate represents an evolution where new workload types like agents drive the creation of new interfaces and abstractions on top of the core system.        |
|   6 | Security is a top priority in Agent Substrate, with a secure-by-default design that mandates sandboxing for every agent and restricts network access unless explicitly permitted by policy enforcement points.                      |
|   7 | Each agent within the substrate has a unique identity, allowing the system to track authorization, origin, and duration of access, while supporting pluggable policy enforcement for custom security needs.                         |
|   8 | Experts advise that not all automation tasks require agents; fixed-behavior scripts remain appropriate for deterministic tasks, while agents are best suited for exploring avenues within defined boundaries.                       |
|   9 | Users are encouraged to start small with agent adoption, using low-cost experimentation to determine if agents provide value over existing automation methods before scaling up.                                                    |
|  10 | For enterprise deployment, teams can choose between distributed clusters for autonomy or centralized management for control, potentially using dedicated node pools to isolate agent workloads from other applications.             |
|  11 | Identity management for agents is an evolving area, with current versions supporting internal identity while discussions continue on implementing on-behalf-of flows to carry user permissions through agent actions.               |
|  12 | In SRE use cases, agents should be scoped with the same tools and data access as human operators, using feedback loops and skill files to constrain behavior and improve incident response accuracy.                                |
|  13 | The fundamental technology behind Agent Substrate relies on existing infrastructure components, repackaged to better serve the unique patterns of agentic workloads.                                                                |

# Video

[![Video thumbnail](https://img.youtube.com/vi/f3HsQwhIAnE/hqdefault.jpg)](https://www.youtube.com/watch?v=f3HsQwhIAnE)

[Watch on YouTube](https://www.youtube.com/watch?v=f3HsQwhIAnE)
