---
layout: default
title: "The Next Generation of Kyverno — Unified... Jim Bugwadia, Nirmata & Justin Munoz, JPMorganChase"
nav_order: 244
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Jim Bugwadia and Justin from JP Morgan Chase’s Connexus team discuss KubeVela’s evolution as a policy-based automation tool for Kubernetes, emphasizing its role in governance beyond simple security."
resource: "https://www.youtube.com/watch?v=TqsF4rvqVnQ"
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

Jim Bugwadia and Justin from JP Morgan Chase’s Connexus team discuss KubeVela’s evolution as a policy-based automation tool for Kubernetes, emphasizing its role in governance beyond simple security.
Justin details how Connexus uses KubeVela to enforce namespace baselining, automate certificate rotation with zero downtime, and integrate change management workflows with Argo CD to ensure compliance in regulated environments.
Bugwadia explains the technical shift from a custom DSL to the CEL (Common Expression Language) standard, highlighting its speed, security, and alignment with native Kubernetes admission policies.
The presentation covers the migration path to KubeVela 1.20, which removes legacy policy types, and outlines future roadmap items including support for AI workloads, gRPC and JSON schema inputs, and integration with the Cedar authorization language.
The speakers conclude by positioning KubeVela as a foundational, deterministic layer for policy enforcement that complements emerging AI-driven and agentic systems in the cloud-native ecosystem.

# Main Points

|   # | Main point                                                                                                                                                           |
| --: | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | Jim Bugwadia and Justin from JP Morgan Chase discuss KubeCon, covering KubeVela's role in Kubernetes governance and AI.                                              |
|   2 | KubeVela was built to codify rules for security, scalability, and best practices, coordinating across security, operations, and development teams.                   |
|   3 | The tool supports full lifecycle resource management through validating, mutating, generating, deleting, and image verification policies.                            |
|   4 | KubeVela migrated from a custom DSL to CEL (Common Expression Language) starting in versions 1.15 and 1.16 for speed, security, and native Kubernetes compatibility. |
|   5 | Native Kubernetes admission policies run in the API server for speed, while KubeVela extends this with reporting, exceptions, and management of existing resources.  |
|   6 | Justin from JP Morgan Chase’s Connexus team uses KubeVela to manage Kubernetes governance, ensuring standards are met without developer friction.                    |
|   7 | Key use cases include namespace baselining, enforcing resource limits, and standardizing network policies and RBAC controls.                                         |
|   8 | KubeVela automates certificate hygiene by performing rolling restarts when new certificates are issued, ensuring zero downtime.                                      |
|   9 | Security posture is improved by disabling unnecessary permissions like node proxy, using audit mode to identify dependencies before enforcement.                     |
|  10 | A novel use case involves intercepting Argo CD sync events to validate change management windows before allowing production deployments.                             |
|  11 | Adoption strategy included starting with a pilot, standardizing policy creation processes, and rolling out changes in a controlled manner.                           |
|  12 | Best practices include using audit mode to understand live environments, treating denial messages as user interfaces, and making paved paths compliant by default.   |
|  13 | Policies should be shipped like code, following standard SDLC processes for vetting and lifecycle management.                                                        |
|  14 | Version 1.20 removes older policy types, requiring migration to separate CRDs for each policy type to improve scalability.                                           |
|  15 | Logic previously written in JSONPath must be converted to CEL expressions, with samples and AI tools available to assist in migration.                               |
|  16 | Version 1.20 introduces support for mutating any JSON payload, allowing policies to apply to Dockerfiles, Terraform, and other infrastructure as code.               |
|  17 | Policy exceptions are enhanced with native time fields and compensating controls to manage exceptions at scale.                                                      |
|  18 | Future roadmap includes expanding KubeVela to cover projects like OpenShell and Agent Substrate, and integrating with AI workloads.                                  |
|  19 | The project aims to make the policy engine usable via SDKs, web services, and admission controllers across the stack.                                                |
|  20 | Upcoming features include gRPC and JSON schema inputs to automatically generate policy knowledge from declared schemas.                                              |
|  21 | A Rust SDK is planned for new ecosystem projects, alongside improvements to the Go SDK.                                                                              |
|  22 | Kubernetes 1.38 will support Cedar for conditional authorization, integrating with KubeVela for deferred authorization checks.                                       |
|  23 | KubeVela serves as a foundational layer for deterministic checks, complementing non-deterministic AI workloads and semantic policies.                                |
|  24 | The team emphasizes that deterministic governance remains critical for preventing breaches and ensuring security in AI-driven environments.                          |

# Video

[![Video thumbnail](https://img.youtube.com/vi/TqsF4rvqVnQ/hqdefault.jpg)](https://www.youtube.com/watch?v=TqsF4rvqVnQ)

[Watch on YouTube](https://www.youtube.com/watch?v=TqsF4rvqVnQ)
