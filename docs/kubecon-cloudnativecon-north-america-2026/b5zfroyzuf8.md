---
layout: default
title: "So You Want to Build a Platform? You Probably Already Have One - Juho Syrjänen, ŌURA"
nav_order: 181
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Juho Syrjänen, a platform engineer at Oura Ring, argues that platform engineering should evolve existing infrastructure rather than rebuilding it from scratch, a stance particularly relevant in the..."
resource: "https://www.youtube.com/watch?v=b5ZFROyzuF8"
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

Juho Syrjänen, a platform engineer at Oura Ring, argues that platform engineering should evolve existing infrastructure rather than rebuilding it from scratch, a stance particularly relevant in the age of AI where traditional centralized Infrastructure as Code (IaC) module registries face scalability and security challenges.
He highlights that the current model, where users or AI agents directly manipulate IaC templates, leads to version drift, "PR storms," and excessive IAM permissions, creating significant operational risks and bottlenecks.
To address this, he proposes a framework that encapsulates existing IaC code into deterministic Kubernetes Custom Resources, allowing users to interact with a simplified, curated API layer while the underlying engine remains unchanged.
This architecture centralizes control, automates updates, and removes the need for users to manage cloud provider IAM policies, thereby enabling safe, self-service capabilities for both human developers and AI agents.
By leveraging tools like Crossplane or Cradix to orchestrate this layer, organizations can maintain their existing IaC investments while providing a secure, scalable platform that supports the increased velocity and autonomy required by modern AI-driven development workflows.

# Main Points

|   # | Main point                                                                                                                                                             |
| --: | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | The speaker, a platform engineer at Oura Ring, argues that platform engineering should evolve existing infrastructure rather than rebuilding it from scratch.          |
|   2 | Traditional centralized Infrastructure as Code (IaC) module registries struggle to scale with increased demand from AI agents in the development loop.                 |
|   3 | Relying on users to manually update IaC module versions leads to neglected upgrades, version drift, and significant maintenance backlogs.                              |
|   4 | AI agents exacerbate these issues by generating a "PR storm" of update requests, overwhelming maintainers and creating security risks through permissive IAM access.   |
|   5 | The proposed solution is to encapsulate existing IaC code into deterministic platform capabilities exposed via Kubernetes Custom Resources (CRs).                      |
|   6 | This approach abstracts complex IaC wiring into simple YAML interfaces, reducing customer-facing code by approximately 90% and lowering cognitive load.                |
|   7 | The underlying IaC engine remains unchanged, serving as the backend for a new API layer that manages versioning and configuration centrally.                           |
|   8 | Platform workflows, such as those built with Crossplane or Cradix, process user intent from CRs and render specific IaC implementations.                               |
|   9 | Centralized management allows the platform to control module versions, IAM policies, and compliance checks, removing these responsibilities from end users.            |
|  10 | The architecture uses GitOps tools like Flux or Argo CD to sync platform-rendered resources to destination clusters where IaC operators apply them to cloud providers. |
|  11 | This model enables true self-service for both humans and AI agents by baking approvals and policies into the platform code rather than relying on manual PR reviews.   |
|  12 | Existing investments in IaC modules and libraries are preserved, allowing teams to reuse proven engineering work while modernizing the user interface.                 |
|  13 | The speaker recommends using CNCF projects like Crossplane or Cradix to implement this orchestrator layer without rewriting the core infrastructure code.              |
|  14 | By stepping out of the way and providing golden paths, platforms can support AI-driven development velocity while maintaining security and compliance.                 |
|  15 | The core advice is to recognize that a platform already exists through current IaC efforts and to focus on changing the interface rather than the engine.              |

# Video

[![Video thumbnail](https://img.youtube.com/vi/b5ZFROyzuF8/hqdefault.jpg)](https://www.youtube.com/watch?v=b5ZFROyzuF8)

[Watch on YouTube](https://www.youtube.com/watch?v=b5ZFROyzuF8)
