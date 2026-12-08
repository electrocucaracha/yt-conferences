---
layout: default
title: "Progressive Delivery for Trust: How Agents Earn the Right to Merge - Darian DeFalco, Transfix"
nav_order: 23
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Daren DiFalco, a Senior Staff SRE at Transfix, presents a framework for safely delegating software engineering tasks to AI agents by balancing model inference with deterministic code and rigorous v..."
resource: "https://www.youtube.com/watch?v=917gPchTrko"
youtube_stats:
  view_count: 0
  like_count: 5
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

Daren DiFalco, a Senior Staff SRE at Transfix, presents a framework for safely delegating software engineering tasks to AI agents by balancing model inference with deterministic code and rigorous verification.
Drawing on his experience in scientific research, he argues that trust in automated systems must be built through reproducible results, calibration, and clear boundaries, rather than blind reliance on the agent’s output.
To address the "curse of riches" where agents generate excessive pull requests, Transfix implements a spectrum of determinism: deterministic code handles routing and eligibility checks, while models handle complex fixes, with human judgment reserved for high-stakes decisions and policy reviews.
The system utilizes ephemeral staging environments, version-controlled "recipes" for agent instructions, and a progressive delivery model that starts in shadow mode before granting auto-merge permissions based on a track record of clean, verified merges.
Ultimately, the goal is to create a "ladder of trust" where permissions are granted narrowly, evidence is continuously audited, and the ability to revoke access or revert changes remains paramount, ensuring that human oversight remains the final authority on what is merged.

# Main Points

|   # | Main point                                                                                                                                                                                                                  |
| --: | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | Daren DiFalco, Senior Staff SRE at Transfix, presents a framework for delegating work to AI agents while maintaining trust and reliability.                                                                                 |
|   2 | Transfix uses AI agents for routine tasks like vulnerability fixes and readme updates, recognizing that producing work is no longer the bottleneck; judgment is.                                                            |
|   3 | The core strategy involves bounding agent work by using deterministic code for decisions that do not require inference, reserving models for tasks needing judgment.                                                        |
|   4 | Vulnerability remediation is a key use case where agents write fixes, run tests in staging, and propose merges, aiming to move from SLA-bound fixes to same-day confidence.                                                 |
|   5 | An early failure occurred when a model ignored a specific recipe and edited a manifest incorrectly, leading to a fix where a deterministic script now routes tickets to the correct recipe.                                 |
|   6 | The system uses Goose, an open-source agent harness, with recipes containing instructions, parameters, and checks, alongside approximately 3,000 lines of script for test planning and verification.                        |
|   7 | Security is enforced through Kubernetes RBAC, short-lived GitHub tokens, and staging environments that sanitize PII and credentials from production snapshots.                                                              |
|   8 | Progressive delivery is implemented via a shadow mode where the agent runs and opens PRs, but an evaluator records actions without executing them, allowing for evidence collection before granting auto-merge permissions. |
|   9 | Auto-merge grants are issued based on 30 consecutive clean merges in a specific ecosystem, defined as checks passing, no manual commits added, and no reverts or follow-ups within 30 days.                                 |
|  10 | Ephemeral staging environments are created per PR using Argo CD, allowing parallel testing with isolated namespaces and hostnames, which are torn down when the PR label is removed.                                        |
|  11 | The workflow distinguishes between building capability and authorizing it, treating grants as separate reviews that can be revoked if evidence stops supporting the permission.                                             |
|  12 | Supervision involves reviewing recipes, policies, and exceptions rather than every individual PR, with lessons learned written back into the procedures to improve future runs.                                             |
|  13 | The approach mirrors scientific practices where trust is built through calibration, reproducible results, and the expectation that understanding will evolve over time.                                                     |
|  14 | The goal is to build a ladder of trust by starting with supervised work, coding decisions once understood, and keeping human judgment where the work requires it.                                                           |
|  15 | Certainty is viewed as a horizon that is approached but never reached, with the focus on finding grounds for confidence and maintaining procedures that are open to correction.                                             |

# Video

[![Video thumbnail](https://img.youtube.com/vi/917gPchTrko/hqdefault.jpg)](https://www.youtube.com/watch?v=917gPchTrko)

[Watch on YouTube](https://www.youtube.com/watch?v=917gPchTrko)
