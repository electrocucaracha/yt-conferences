---
layout: default
title: "5,000 Nodes in Minutes, Twice in a Week: A Pattern for Fleet-Wide Node... Alex Yuskauskas, NVIDIA"
nav_order: 41
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: 'Alex, a maintainer of NVIDIA’s Node Write project, explains how the team addressed the challenge of verifying kernel vulnerability patches, specifically for the "copy fail" and "dirty frag" issues.'
resource: "https://www.youtube.com/watch?v=eLycKsWtKQc"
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

Alex, a maintainer of NVIDIA’s Node Write project, explains how the team addressed the challenge of verifying kernel vulnerability patches, specifically for the "copy fail" and "dirty frag" issues.
The core problem was that standard tools like `rmmod` could silently fail to remove modules if they were in use, leaving nodes vulnerable despite appearing patched.
To solve this, the team implemented a rigorous verification check within a Kubernetes job that ensures the module is actually removed from `proc modules`, treating any failure as a visible job error rather than a silent success.
This approach allowed for automated, auditable rollouts across 16 clusters and thousands of nodes, where the status is a simple enum (complete, in progress, erroring, blocked) that enables SRE agents to reliably monitor progress and escalate issues to humans when necessary.
By bundling the change and the check into a single package, the team created a reusable framework for applying and verifying various system configurations, ensuring that "done" is a verifiable state rather than an assumption.

# Main Points

|   # | Main point                                                                                                                  |
| --: | --------------------------------------------------------------------------------------------------------------------------- |
|   1 | Alex works on the NVIDIA node write project, a controller for modifying operating systems on nodes.                         |
|   2 | The core challenge is verifying that system modifications actually took effect, not just applying them.                     |
|   3 | A kernel vulnerability named copy fail required patching via a drop-in file and module unload.                              |
|   4 | The standard rmmod command silently fails to remove modules if they are in use, creating a false sense of security.         |
|   5 | Nodes appeared fixed but remained vulnerable until a reboot, which is undesirable for GPU nodes due to scheduling downtime. |
|   6 | A second vulnerability, dirty frag, arrived shortly after, highlighting the need for a more robust verification method.     |
|   7 | The solution involved making the verification check unreasonable by requiring the module to be absent from proc modules.    |
|   8 | The check runs as a Kubernetes job on each node, marking vulnerable nodes as failed jobs with persistent logs.              |
|   9 | An off switch exists for exceptions but is recorded in the resource to ensure visibility and deter misuse.                  |
|  10 | Rollout status is derived from job status, allowing a single kubectl get command to show progress and failures.             |
|  11 | The status field uses a fixed enum of values: complete, in progress, erroring, and blocked.                                 |
|  12 | An SRE agent skill was built to poll this status, stopping and alerting humans on errors or blocks.                         |
|  13 | The agent correctly identified scheduling issues caused by tainted control planes that prevented job completion.            |
|  14 | The system was deployed across 16 clusters and thousands of nodes in thirty minutes without manual monitoring.              |
|  15 | When dirty frag appeared, both vulnerabilities were folded into a single package driven by a list of modules to disable.    |
|  16 | This approach allows new CVEs to be patched via simple YAML changes without modifying the controller.                       |
|  17 | The pattern is generalizable to sysctl changes, app packages, or file modifications in /etc.                                |
|  18 | The key takeaway is to ship the change and the check together, declaring them as a resource for auditability.               |
|  19 | The controller and packages are open source, with links provided for implementation.                                        |

# Video

[![Video thumbnail](https://img.youtube.com/vi/eLycKsWtKQc/hqdefault.jpg)](https://www.youtube.com/watch?v=eLycKsWtKQc)

[Watch on YouTube](https://www.youtube.com/watch?v=eLycKsWtKQc)
