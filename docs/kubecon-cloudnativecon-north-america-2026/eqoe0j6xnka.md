---
layout: default
title: "Demystifying Upgrades for Stateful, Dormant AI Agents: Unleashing... Zhang Zhen, Alibaba Group"
nav_order: 141
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "This presentation by an OpenCruise maintainer focuses on the often-overlooked day-to-day operations of upgrading agent sandboxes, particularly in cloud-based environments where agents require frequ..."
resource: "https://www.youtube.com/watch?v=eQoE0J6xnkA"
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

This presentation by an OpenCruise maintainer focuses on the often-overlooked day-to-day operations of upgrading agent sandboxes, particularly in cloud-based environments where agents require frequent updates for security patches and feature enhancements.
The talk highlights the challenge of preserving critical agent state, such as session contexts and installed tools, which is typically lost during standard restarts, and notes that most sandboxes remain in a hibernated state to save costs.
OpenCruise Agents, a Kubernetes-native operator, addresses these issues by providing multiple upgrade strategies, including simple warm pool refreshes, in-place pod resizing during sandbox claims, and more complex methods for running sandboxes.
These advanced strategies include recreate upgrades with lifecycle hooks for state backup and restore, in-place image updates for sidecars, checkpoint-restore mechanisms to preserve writable layers while changing non-image fields, and an installer-based approach that mimics traditional software installation to update images while retaining existing data.
Additionally, the system introduces a Sandbox Service abstraction that acts as a stable endpoint for session-based workloads, enabling fleet-level rolling updates and ensuring consistent session management across sandbox replicas.
The session concludes with a discussion on the importance of taking filesystem checkpoints before upgrades to facilitate safe rollbacks in case of incompatibility, and explains that ongoing operations are locked and must complete before an upgrade can proceed.

# Main Points

|   # | Main point                                                                                                                                                                                                                                       |
| --: | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
|   1 | The talk focuses on day-to-day sandbox upgrade operations rather than creation or scaling, addressing the need for frequent updates to agent harnesses and CVE patches.                                                                          |
|   2 | Agent sandboxes often lose critical state, such as session contexts and installed tools, upon restart, and typically lack workload support like stable endpoints or replica control.                                                             |
|   3 | In production environments, approximately 99% of sandboxes are in a hibernated state, meaning upgrade operations must efficiently handle paused instances.                                                                                       |
|   4 | OpenCruise Agents is a Kubernetes-native sandbox operator that uses pods as sandboxes, supporting both E2B APIs for AI engineers and Kubernetes APIs for infrastructure teams.                                                                   |
|   5 | The system provides out-of-the-box support for L4/L7 traffic policies, token management, and specific sandbox operation APIs including SandboxSet, SandboxClaim, and SandboxUpdateJob.                                                           |
|   6 | Storage support includes traditional static mounts defined in advance and on-demand dynamic mounts that allow separate volume storage for individual sandboxes during claim operations.                                                          |
|   7 | Upgrading the warm pool is straightforward as it functions like a deployment, allowing template changes such as image updates with controlled rollout strategies.                                                                                |
|   8 | During the sandbox claim operation, users can perform in-place customization, such as updating images to canary versions or resizing CPU resources using native Kubernetes capabilities.                                                         |
|   9 | To upgrade running sandboxes, the system identifies idle instances using time-based deadlines or probe-based mechanisms that check for active sessions before proceeding.                                                                        |
|  10 | The SandboxUpdateJob resource defines the scope of upgrades via label selectors and state filters, allowing the operator to wake paused sandboxes, upgrade them, and return them to a paused state.                                              |
|  11 | A key challenge in upgrading running sandboxes is the overlay filesystem, where preserving the writable upper layer while changing the immutable lower image layer can cause unpredictable file system states.                                   |
|  12 | The recreate upgrade strategy solves this by using lifecycle hooks to back up data to shared storage, recreating the pod with a new image, and restoring the data, though it requires predefined shared volumes.                                 |
|  13 | The in-place update strategy patches container images without recreating the pod, which is useful for updating sidecars or using empty directories as temporary backup volumes when shared storage is unavailable.                               |
|  14 | The checkpoint restore strategy takes a filesystem-only snapshot of the running sandbox, recreates the pod with non-image changes, and restores the writable layer from the checkpoint to preserve state.                                        |
|  15 | The installer upgrade strategy mimics traditional software installation by injecting an installer container to copy files into the sandbox root filesystem and restart applications, allowing image updates while preserving the writable layer. |
|  16 | The SandboxService abstraction acts as a session-based workload, providing stable endpoints and managing the mapping between session IDs and sandboxes to support fleet-level rollouts.                                                          |
|  17 | Rolling out a SandboxService involves creating new sandboxes, routing traffic to them, and draining old sandboxes to ensure consistent session IDs throughout the upgrade process.                                                               |
|  18 | Recent releases include recreate and checkpoint upgrade strategies, while the installer upgrade strategy is planned for the next release.                                                                                                        |
|  19 | For safe rollbacks, users are advised to create a filesystem-only checkpoint before upgrading to allow restoration if the new version is incompatible.                                                                                           |
|  20 | Sandbox upgrades are locked via annotations to prevent concurrent operations, ensuring that any ongoing requests complete before the upgrade process begins.                                                                                     |

# Video

[![Video thumbnail](https://img.youtube.com/vi/eQoE0J6xnkA/hqdefault.jpg)](https://www.youtube.com/watch?v=eQoE0J6xnkA)

[Watch on YouTube](https://www.youtube.com/watch?v=eQoE0J6xnkA)
