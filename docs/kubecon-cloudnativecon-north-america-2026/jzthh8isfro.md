---
layout: default
title: "Running MCP Servers at Scale: Sandboxed Tool... Harkirat Singh, Freelancer & Hrittik Roy, vCluster"
nav_order: 348
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "The transcript presents a technical overview of running Model Context Protocol (MCP) servers at scale, emphasizing the need for robust sandboxing and isolation to secure multi-user environments."
resource: "https://www.youtube.com/watch?v=JZtHH8ISFro"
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

The transcript presents a technical overview of running Model Context Protocol (MCP) servers at scale, emphasizing the need for robust sandboxing and isolation to secure multi-user environments.
It distinguishes between the MCP interface, which handles tool discovery, and the underlying execution runtime, which must provide secure, isolated boundaries for each user’s workspace to prevent data leakage and unauthorized access.
The speaker advocates for a layered architecture that separates logical workspace handles from physical pod addresses, allowing for secure updates and efficient resource management without exposing sensitive credentials or breaking user continuity.
To address latency issues associated with creating new pods for every request, the presentation introduces the concept of warm sandboxes and pool management, where pre-provisioned environments are allocated to users to ensure fast initial tool calls.
Additionally, it covers critical operational aspects such as network egress policies, dynamic storage mounting for private data, and lifecycle management strategies for pausing, restoring, and upgrading sandboxes while preserving state.
The core takeaway is that while infrastructure tools like OpenCruise provide the machinery for sandbox allocation and lifecycle, the application layer remains responsible for user authorization, identity resolution, and defining the specific security and continuity requirements for each tenant.

# Main Points

|   # | Main point                                                                                                                                                                                                          |
| --: | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | MCP is ubiquitous in modern tooling, but understanding the full stack including obsolescence, upgrades, tenancy, and network policies is critical for secure agent management.                                      |
|   2 | Running MCP servers at scale requires preserving continuity across tool calls and agents, ensuring that identity and workspace ownership remain consistent for each user.                                           |
|   3 | Sharing workspace directories or credentials between users like Alice and Bob creates security risks where one user can modify another's dependencies or access private files.                                      |
|   4 | Creating a fresh pod for every call is inefficient because it causes context loss; instead, a persistent sandbox boundary is needed to reuse tool calls and maintain state.                                         |
|   5 | MCP has three distinct responsibilities: describing tool discovery and invocation, deciding which environment a caller may use via a workspace service, and supplying the execution runtime and isolation boundary. |
|   6 | Installing an MCP server does not implement the workspace service or execution runtime responsibilities, which must be handled separately to ensure proper isolation and policy enforcement.                        |
|   7 | The architecture separates the MCP interface, workspace service, and sandbox runtime, allowing logical handles to remain stable even when the underlying execution environment or pod address changes.              |
|   8 | Isolation boundaries include Kubernetes namespaces for team policy and quotas, separate pods for each execution workspace, and hardened configurations like non-root execution and seccomp limits.                  |
|   9 | Network policies must be narrowly scoped to define legitimate destinations for tool calls, using ingress policies and credential injection to prevent unauthorized access or data leakage.                          |
|  10 | A proxy can attach approved upstream credentials without exposing them to the sandbox environment, while MCP tool policy governs sandbox code and network enforcement controls traffic.                             |
|  11 | Creating a new pod for every request introduces significant latency due to image pulling, scheduling, and workspace setup, making the agent feel slow to users.                                                     |
|  12 | Warming sandboxes is a key solution to reduce latency, using Kubernetes resources like SandboxSet to define warm inventory and SandboxClaim to allocate unused instances from the pool.                             |
|  13 | The pool target defines the reserve inventory size, not the global capacity limit, allowing the system to handle more active users than the pool size by managing claims and replacements separately.               |
|  14 | Dynamic volume mounts and persistent volume claims are used to inject user-specific private data into sandboxes only after authorization, keeping generic pools free of sensitive information.                      |
|  15 | Measuring allocation latency separately from the first successful tool call latency is critical for understanding performance bottlenecks and optimizing the user experience.                                       |
|  16 | Burst handling requires monitoring arrival rates and refill delays, with pool auto-scalers adjusting reserve sizes based on capacity targets and bounded pool limits.                                               |
|  17 | Idle workspaces consume resources even with low CPU activity, requiring policies to decide between keeping them running, pausing them with checkpoints, or ending them to free capacity.                            |
|  18 | Checkpointing and restoring sandboxes depends on the backend provider, with considerations for memory preservation, connection drops, and ensuring private checkpoints do not share baseline data.                  |
|  19 | Upgrading sandboxes involves choosing between recreate mode, which loses process memory and IP, and checkpoint-restore mode, which retains the root file system but cannot change the business container image.     |
|  20 | The overall architecture separates concerns: the application owns user authorization and workspace logic, while OpenCruise handles sandbox allocation, lifecycle, and Kubernetes integration.                       |
|  21 | Different types of MCP calls, such as Bash requiring a Linux environment versus network-based servers, should use separate sandboxing policies to avoid heavy overhead and ensure appropriate isolation.            |

# Video

[![Video thumbnail](https://img.youtube.com/vi/JZtHH8ISFro/hqdefault.jpg)](https://www.youtube.com/watch?v=JZtHH8ISFro)

[Watch on YouTube](https://www.youtube.com/watch?v=JZtHH8ISFro)
