---
layout: default
title: "Managing Data at Scale: Best Practices and... Maciej Szulik, Defense Unicorns  & Janet Kuo, Google"
nav_order: 267
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "The SIG-Apps session outlines the evolution of Kubernetes core workload APIs and new sub-projects designed to address the challenges of managing AI and large-scale batch workloads."
resource: "https://www.youtube.com/watch?v=ZvPCu4pLaI8"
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

The SIG-Apps session outlines the evolution of Kubernetes core workload APIs and new sub-projects designed to address the challenges of managing AI and large-scale batch workloads.
Key updates to core APIs include the introduction of job pod failure policies, the integration of gang scheduling into the Job and Deployment controllers, and enhancements to StatefulSets such as the recreate update strategy and max unavailable limits.
To support complex AI inference and training scenarios, the team highlighted several sub-projects, including JobSet for distributed ML, LeaderWorkerSet for multi-host inference, and the Agent Sandbox for isolated stateful workloads like AI agents.
Additionally, new initiatives such as the MCP Lifecycle Operator and DevOps Bench aim to secure tool connectivity and evaluate agent safety, while a newly announced Workload Conformance Working Group seeks to establish standards for workload behavior across the ecosystem.
The presentation concluded by emphasizing cross-SIG collaborations, particularly with SIG-Scheduling, to ensure that these new features integrate seamlessly with existing schedulers like Volcano and Kueue as they mature toward general availability.

# Main Points

|   # | Main point                                                                                                                                                                                                              |
| --: | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | SIG Apps focuses on application user experience, owning core workload APIs like Deployment, StatefulSet, and DaemonSet, while developing application-level tools and defining Kubernetes-native standards for AI.       |
|   2 | New requirements from AI have introduced challenges to Kubernetes, prompting the modernization of core workload APIs and the introduction of new subprojects to support large-scale batch and AI training workloads.    |
|   3 | The Job Pod Failure Policy has been enhanced with a new field to define failure conditions, allowing higher-level controllers to act on failures by using readable names or indices in the condition message.           |
|   4 | Workload-to-work scheduling, or gang scheduling, is being integrated into the Job and Deployment controllers to enable bulk scheduling of pods, solving the limitation of scheduling pods one at a time.                |
|   5 | The Job controller has undergone three iterations of gang scheduling integration, moving from alpha to beta, while the Deployment controller is currently in the process of adopting these changes.                     |
|   6 | StatefulSet updates have introduced a recreate update strategy, which removes and recreates pods based on the pod management policy, addressing user complaints about manual intervention during stuck rollouts.        |
|   7 | The maxUnavailable feature for StatefulSets allows users to define the number or percentage of pods that can be unavailable during a rollout, improving control over parallel pod management.                           |
|   8 | Terminating pods in Deployments now expose information about the number of replicas being terminated, providing better visibility for higher-level controllers and improved resource usage insights.                    |
|   9 | Suspended jobs can now modify resource usage for pods, a feature that has been in beta and is expected to land in the next release, allowing for dynamic adjustment of cluster resources.                               |
|  10 | The JobSet subproject supports running groups of coordinated jobs as a single unit for distributed ML training and HPC, with improved integration for gang scheduling and in-place sidecar restarts.                    |
|  11 | LeaderWorkerSet manages multi-host and disaggregated AI inference workloads, reaching a 1.0 release milestone with support for LLM disaggregated serving and gang scheduling.                                           |
|  12 | The Agent Sandbox subproject provides isolated stateful singleton workloads for AI agents, code execution, and RL rollouts, featuring warm pools for fast start times and SDK support for Go, Python, and TypeScript.   |
|  13 | The MCP Lifecycle Operator facilitates secure routing for MCP servers, supporting session affinity and aiming for better integration with the Agent Sandbox subproject.                                                 |
|  14 | DevOps Bench is a new subproject designed to test AI agents in real cloud clusters, simulating failure modes to determine blast radius and containment risks.                                                           |
|  15 | A new subproject addresses the limitations of PodDisruptionBudgets by introducing concepts for business hours and maintenance windows to prevent disruptions during specific time zones.                                |
|  16 | The Workload Conformance Working Group, announced in the keynote, aims to define standards for workload conformance, distinct from platform-level Kubernetes conformance, and is currently in a work-in-progress stage. |
|  17 | Cross-SIG collaboration includes work with SIG Scheduling on workload-aware scheduling and topology scheduling, as well as with SIG Node on graceful node drain and controller reliability.                             |
|  18 | The Node Lifecycle and Controller Reliability Working Group focuses on issues like stale controller consistency, where controllers may make decisions based on outdated informer cache data.                            |
|  19 | Gang scheduling in core Kubernetes is expected to converge with existing solutions like Volcano and KAI Scheduler, simplifying logic and allowing these projects to reuse core primitives for better performance.       |
|  20 | The term "workload" is used in various contexts within Kubernetes, including workload controllers, workload resources, and workload conformance, which can lead to confusion despite referring to different concepts.   |
|  21 | The community is invited to join SIG Apps meetings, Slack channels, and mailing lists to discuss future directions and contribute to the evolution of Kubernetes workload management.                                   |

# Video

[![Video thumbnail](https://img.youtube.com/vi/ZvPCu4pLaI8/hqdefault.jpg)](https://www.youtube.com/watch?v=ZvPCu4pLaI8)

[Watch on YouTube](https://www.youtube.com/watch?v=ZvPCu4pLaI8)
