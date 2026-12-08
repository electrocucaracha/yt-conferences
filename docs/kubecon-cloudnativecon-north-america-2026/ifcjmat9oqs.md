---
layout: default
title: "Kagent 1.0 with Agent Substrate - Peter Jausovec, Solo.io"
nav_order: 315
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Peter, a KubeEdge maintainer, introduces KubeEdge 1.0, a CNCF project that enables running AI agents on Kubernetes by defining them as standard resources."
resource: "https://www.youtube.com/watch?v=iFcjmAT9oQs"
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

Peter, a KubeEdge maintainer, introduces KubeEdge 1.0, a CNCF project that enables running AI agents on Kubernetes by defining them as standard resources.
The major update in this release is the introduction of the agent substrate, which replaces traditional deployments and pods with a new architecture of worker pools and actors, where each actor represents a sandboxed agent instance capable of running thousands per single pod.
This substrate enhances security by providing each actor with its own file system and cryptographic identity, while an egress gateway manages external traffic and injects real credentials, ensuring no API keys or secrets are stored within the actors themselves.
Additionally, KubeEdge 1.0 features support for standalone sandboxes, multi-harness compatibility, scheduled cron runs, and a refreshed user interface that includes shared chat sessions and MCP UI widgets.
The project has seen significant growth in contributors and community engagement, with upcoming events including a Project Pavilion presence and a "contrib first" session to help new users get started.

# Main Points

|   # | Main point                                                                                                                                                                   |
| --: | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | KubeEdge is a CNCF project that allows users to run agents on Kubernetes by defining agents, models, MCP tools, and prompts in YAML files.                                   |
|   2 | The KubeEdge controller creates a deployment, service, and pod for each agent defined in the cluster.                                                                        |
|   3 | The project has experienced significant growth in stars, forks, releases, and a doubling of contributors over the last seven to eight months.                                |
|   4 | KubeEdge 1.0 introduces the agent substrate runtime, replacing standard deployments and pods with workers, worker pools, and actors.                                         |
|   5 | The new version supports standalone sandboxes and multi-harness capabilities, allowing the execution of various container images and homegrown harnesses that implement A2A. |
|   6 | Users can schedule agent runs using cron jobs and access a refreshed user interface.                                                                                         |
|   7 | New UI features include the ability to share chat sessions between different users, MCP UI chat widgets, and prompt templates.                                               |
|   8 | In the agent substrate architecture, a worker pool consists of workers, where each worker is a pod that can host multiple actors.                                            |
|   9 | An actor represents a single agent instance or session, enabling thousands of sandboxed actors to run within a single worker pod.                                            |
|  10 | Each actor has its own isolated file system and is sandboxed by default to ensure security.                                                                                  |
|  11 | Agents receive their own cryptographic identity, and an egress gateway authorizes all external traffic from the actor.                                                       |
|  12 | No API keys or secrets are stored inside the actors; instead, agents send placeholders and the gateway injects real credentials for external calls.                          |
|  13 | The KubeEdge team will be present at the Project Pavilion on Tuesday and Thursday.                                                                                           |
|  14 | A Contrib First session for getting started with contributing to KubeEdge is scheduled for Thursday at 11:00 a.m.                                                            |
|  15 | Community calls are held every Tuesday to support user engagement and development.                                                                                           |
|  16 | Links to the GitHub repository and the kagent.dev site are provided for documentation and getting started.                                                                   |

# Video

[![Video thumbnail](https://img.youtube.com/vi/iFcjmAT9oQs/hqdefault.jpg)](https://www.youtube.com/watch?v=iFcjmAT9oQs)

[Watch on YouTube](https://www.youtube.com/watch?v=iFcjmAT9oQs)
