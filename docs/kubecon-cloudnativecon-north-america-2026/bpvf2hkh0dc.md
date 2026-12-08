---
layout: default
title: "Agentic AI, Assembled in the Open - Jorge Palma, Microsoft"
nav_order: 370
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "At KubeCon, the speakers address the challenges of agent persistence and reproducibility by introducing two open-source projects: Agent Sessions and Agent Suite."
resource: "https://www.youtube.com/watch?v=BpVF2hKh0Dc"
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

At KubeCon, the speakers address the challenges of agent persistence and reproducibility by introducing two open-source projects: Agent Sessions and Agent Suite.
Agent Sessions solves the issue of lost agent work when compute resources are released by routing model calls through a host that records completions in a hash-linked, append-only journal.
This architecture allows for deterministic replay, forking, and verification of agent behavior without requiring new model calls, ensuring that sessions outlive the underlying pods and can be resumed exactly where they left off.
Complementing this, Agent Suite provides a portable agent definition via a JSON file that specifies instructions, tool providers, and evaluation cases, enabling versioned and reproducible agent configurations.
The presentation demonstrates a practical workflow for handling a critical vulnerability in the XZ compression library, where an incident lead agent delegates tasks to an impact analyst and a remediation planner, pausing to release compute resources while awaiting human approval before resuming the session to finalize the fix.

# Main Points

|   # | Main point                                                                                                                                                                     |
| --: | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
|   1 | AI agent execution in Kubernetes sandboxes faces challenges regarding data persistence and reproducibility when compute resources are released.                                |
|   2 | The core problem is that agent memory is lost when the sandbox terminates, and re-running agents yields non-deterministic results due to model variability.                    |
|   3 | A proposed solution inverts the architecture by routing agent model calls through a host that records completions in an append-only, hash-linked journal.                      |
|   4 | This journal allows for exact replay of agent sessions without new model calls, ensuring byte-for-byte identical results and enabling verification.                            |
|   5 | The system supports forking sessions at any point in the journal, allowing child sessions to inherit history and diverge independently.                                        |
|   6 | Agent Sessions is being open-sourced, providing a slim API to start and resume sessions on top of existing sandbox layers.                                                     |
|   7 | A second open-source project, Agent Suite, provides a portable agent definition via a JSON file that specifies instructions, tool providers, and evaluation cases.             |
|   8 | Changes to the agent definition file increment the version, with instructions pinned by a digest to ensure consistency.                                                        |
|   9 | A practical example involves an incident lead agent handing off tasks to an impact analyst and a remediation planner to address a vulnerability in the XZ compression library. |
|  10 | The remediation planner pauses to wait for human SRE approval, demonstrating a critical feature where sessions outlive the underlying pods.                                    |
|  11 | While waiting for human approval, the compute resources are released, preventing idle costs and wasted cycles.                                                                 |
|  12 | The suspended session state releases the microVM, and the session can be resumed exactly where it left off when the approval is granted.                                       |
|  13 | Full demonstrations of the workflow are available at the Microsoft booth or online, showcasing the suspension and resumption capabilities.                                     |

# Video

[![Video thumbnail](https://img.youtube.com/vi/BpVF2hKh0Dc/hqdefault.jpg)](https://www.youtube.com/watch?v=BpVF2hKh0Dc)

[Watch on YouTube](https://www.youtube.com/watch?v=BpVF2hKh0Dc)
