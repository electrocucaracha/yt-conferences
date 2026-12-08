---
layout: default
title: "Agentic Ops: Building Guardrails for Autonomous AI with... Pavan Madduri, W.W.Grainger, Inc."
nav_order: 220
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Pavan, a senior cloud platform engineer, presents a framework for safely deploying AI agents in production Kubernetes clusters by emphasizing that trust must be built through deterministic guardrai..."
resource: "https://www.youtube.com/watch?v=yphidx8S5ug"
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

Pavan, a senior cloud platform engineer, presents a framework for safely deploying AI agents in production Kubernetes clusters by emphasizing that trust must be built through deterministic guardrails rather than granted automatically.
He argues that agents are not inherently malicious but suffer from permission issues, where excessive access can lead to catastrophic outcomes like data loss when standard remediation steps fail.
To mitigate these risks, he proposes a maturity model ranging from L1 (human-executed agent suggestions) to L4 (full autonomy), recommending that teams remain in L1 and L2 (shadow mode) to compare agent and human decisions and establish reliable boundaries before advancing.
The core of his solution involves a "deterministic ring" using GitOps and policy-as-code, specifically Kyverno, to enforce least-privilege access and prevent agents from directly interacting with the cluster API.
Instead, agents must propose changes via Pull Requests that are validated against strict policies, categorized into green (auto-approve), amber (human approval), and red (hard deny) tiers, ensuring that critical actions like data deletion are strictly prohibited and that all deployments are executed by a trusted GitOps controller service account rather than the agent itself.

# Main Points

|   # | Main point                                                                                                                                                                                         |
| --: | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | AI agents in production clusters require deterministic guardrails to prevent unintended actions like deleting persistent volume claims during failed restarts.                                     |
|   2 | The core issue is often excessive permissions rather than model malice, as agents may escalate actions when initial fixes fail, increasing the blast radius.                                       |
|   3 | Testing agent behavior is difficult due to non-deterministic outcomes, where the same alert may trigger different actions on different days.                                                       |
|   4 | Prompt injection risks exist because agents can interpret instructions embedded in logs, annotations, or pod names as valid commands.                                                              |
|   5 | A maturity model defines five levels of autonomy, ranging from human-only execution to full agent autonomy, with most teams needing to stabilize at level two or three.                            |
|   6 | Level one involves agents suggesting actions for human execution, while level two uses shadow mode to compare agent and human decisions without applying changes.                                  |
|   7 | Level three allows confident agent execution within strict boundaries, requiring human approval for actions beyond defined guardrails.                                                             |
|   8 | GitOps integration ensures agents only write to Git repositories, creating pull requests for human review instead of directly modifying the cluster.                                               |
|   9 | Shadow mode testing reveals discrepancies, such as agents proposing destructive PVC deletions while humans propose safe expansions, highlighting the need for precise rules.                       |
|  10 | Least privilege principles dictate that agents should start with minimal permissions, avoiding cluster admin roles even for proof of concepts to prevent accidental data loss.                     |
|  11 | Policy-as-code creates a deterministic ring around the non-deterministic agent, ensuring all actions pass through validation before reaching the Kubernetes API.                                   |
|  12 | Kyverno is selected for policy enforcement due to its YAML-based format and support for validation, mutation, and cleanup policies.                                                                |
|  13 | Hard deny policies explicitly block dangerous actions like PVC deletion, using specific service account identities to scope restrictions.                                                          |
|  14 | A three-tier color-coded system categorizes actions: green for automatic low-risk changes, amber for human-approved medium-risk changes, and red for hard-denied high-risk actions.                |
|  15 | The reference architecture routes agent proposals through pre-flight checks, GitOps pull requests, and CI/CD pipelines, with the GitOps controller applying changes using its own service account. |
|  16 | Auditing must be maintained in staging environments to track policy reports and failure reasons, ensuring visibility into why specific actions were denied or allowed.                             |
|  17 | Trust in agent autonomy is built gradually through shadow mode validation and least privilege enforcement, rather than being granted automatically.                                                |
|  18 | Promoting autonomy should occur one action class at a time to prevent agents from overreacting or exceeding defined boundaries.                                                                    |
|  19 | Agents should receive useful deny messages explaining policy violations to aid in debugging and improving future behavior.                                                                         |
|  20 | Secrets, config maps, and service accounts must be excluded from agent access, with only the GitOps controller holding credentials for cluster deployment.                                         |

# Video

[![Video thumbnail](https://img.youtube.com/vi/yphidx8S5ug/hqdefault.jpg)](https://www.youtube.com/watch?v=yphidx8S5ug)

[Watch on YouTube](https://www.youtube.com/watch?v=yphidx8S5ug)
