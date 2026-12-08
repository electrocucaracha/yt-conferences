---
layout: default
title: "Zero-Gap GPU Execution: Building Secure, Pre-Warmed Pod Runtimes... Ankit Goyal & Cong Gu, LinkedIn"
nav_order: 226
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Ankit and Frank from LinkedIn’s AI platforms team present Firepool, a control plane designed to optimize GPU job execution for AI agents and reinforcement learning workloads."
resource: "https://www.youtube.com/watch?v=j0kV0TekF3c"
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

Ankit and Frank from LinkedIn’s AI platforms team present Firepool, a control plane designed to optimize GPU job execution for AI agents and reinforcement learning workloads.
The system addresses the inefficiency of traditional GPU pod creation, which incurs significant cold-start latency, by maintaining a pool of pre-initialized "warm" pods that are ready to accept jobs immediately.
Firepool dynamically manages this capacity based on demand and introduces a "zero gap" feature that utilizes Harmi and Volcano to park standby pods on GPUs already running active jobs, thereby improving utilization without reserving additional hardware.
To ensure security and tenant isolation, the platform enforces strict reuse policies, such as verified process cleanup and owner-specific pod reservation, while sandboxing agents with least-privilege access and sidecar proxies for credential management.
In production, Firepool reduces job startup times from approximately 22 seconds to under one second, with 95% of requests served from warm or standby pods, significantly accelerating agent loops and enabling complex tasks like model migration and automated research to run efficiently within LinkedIn’s multi-tenant infrastructure.

# Main Points

|   # | Main point                                                                                                                                                  |
| --: | ----------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | Firepool is a control plane at LinkedIn for running GPU jobs for AI agents and reinforcement learning workloads.                                            |
|   2 | Key motivating workflows include Autopilot for TensorFlow to PyTorch migration, Auto Research for hypothesis-driven experiments, and genetic RL training.   |
|   3 | These workloads require GPUs repeatedly but not continuously, creating a need to balance low latency with high GPU utilization.                             |
|   4 | Running agents directly on GPU nodes wastes capacity during reasoning phases, while launching new pods on CPU nodes incurs high cold start penalties.       |
|   5 | Cold start times for new GPU pods range from 20 to 30 seconds with cached images and up to 10 minutes without.                                              |
|   6 | Firepool maintains a pool of warm pods that are pre-started and ready to accept work, eliminating pod creation from the critical path.                      |
|   7 | The system dynamically manages warm pool capacity by monitoring job queues, scaling up during demand spikes and scaling down when idle.                     |
|   8 | The Firepool broker consists of job management components like the REST API and pool controller, and execution components like the dispatcher and executor. |
|   9 | Job submission is non-blocking, returning a job ID immediately while the agent continues reasoning or performs other tasks.                                 |
|  10 | The API is designed for AI agents, rejecting unknown fields to prevent hallucinations and providing specific error classes for clear retry logic.           |
|  11 | Pod assignment follows a preference order: same caller idle pod, never-used idle pod, standby pod on busy GPU, or new pod creation.                         |
|  12 | Distributed training jobs use executors to claim multiple pods atomically, ensuring all-or-nothing gang scheduling.                                         |
|  13 | Warm pods use a shared base image to maximize reuse, with job-specific code and dependencies fetched at runtime.                                            |
|  14 | Safety rules for pod reuse include verified reset of process trees, owner-only reuse, and reuse tags to mark pods for retirement if tags mismatch.          |
|  15 | Zero Gap technology parks standby pods on GPUs already running jobs using Harmi and Volcano for scheduling slots.                                           |
|  16 | Only one pod actively uses the GPU at a time, while standby pods wait to take over immediately when the active job finishes.                                |
|  17 | Zero Gap reduces median handover time from 51 seconds to under one second in benchmarks with different reuse tags.                                          |
|  18 | Future plans include supporting standby pods with different container images on the same GPU to handle heterogeneous environments.                          |
|  19 | Security is enforced through sandboxing with no egress by default, using sidecar proxies for external communication and credential injection.               |
|  20 | A checkpoint daemon persists agent state to prevent data loss during long-running tasks, distinct from training checkpoints.                                |
|  21 | Production data shows 19 out of 20 pod requests are served from warm or standby pods, significantly reducing wait times.                                    |
|  22 | Firepool operates on spare cluster capacity, reclaiming resources from idle teams to support research workloads without impacting SLA-bound jobs.           |
|  23 | The team plans to open-source Firepool to collaborate with the community on AI agent and GPU infrastructure challenges.                                     |

# Video

[![Video thumbnail](https://img.youtube.com/vi/j0kV0TekF3c/hqdefault.jpg)](https://www.youtube.com/watch?v=j0kV0TekF3c)

[Watch on YouTube](https://www.youtube.com/watch?v=j0kV0TekF3c)
