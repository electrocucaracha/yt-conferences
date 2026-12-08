---
layout: default
title: "Dockerfiles Made Software Reproducible. What Makes an Agent Reproducible? - Per Krogslund"
nav_order: 380
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Per, Director of Developer Programs at Docker, presents a Birds of a Feather session on solving the non-determinism and security challenges of AI coding agents by introducing the Docker Sandbox Kit..."
resource: "https://www.youtube.com/watch?v=bGJ5NSg1Z5A"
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

Per, Director of Developer Programs at Docker, presents a Birds of a Feather session on solving the non-determinism and security challenges of AI coding agents by introducing the Docker Sandbox Kit spec.
He argues that standard containers are insufficient as security boundaries for agents because they lack mechanisms to define capabilities and authorities, often leading to risks like Docker socket exploits.
To address this, Docker has open-sourced a specification that builds on the OCI ecosystem by using annotations to define an agent’s required network policies, credentials, and device access in a separate YAML file alongside the Dockerfile.
This approach allows for a secure, reproducible runtime, such as Docker SBX, which uses a microVM to enforce these policies and isolates real credentials by swapping them with sentinels during outbound requests.
The session demonstrates how these "kits" can be built, distributed via standard registries, and layered with mixins to create standardized, secure agent environments that integrate seamlessly into existing CI/CD pipelines and organizational workflows.

# Main Points

|   # | Main point                                                                                                                                                                                    |
| --: | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | The session addresses the non-deterministic nature of coding agents and the need for reproducible, secure, and scalable execution environments.                                               |
|   2 | Developers currently face a trade-off between slow manual approval of agent actions and fast but risky autonomous execution, often referred to as YOLO mode.                                  |
|   3 | Trusting agents requires knowing the workload contents, system packages, runtimes, dependencies, and the specific resources and capabilities the agent is authorized to use.                  |
|   4 | These configurations must be shareable, detectable for drift, and enforceable at scale across teams and organizations to ensure consistent experiences.                                       |
|   5 | Standard Docker containers are insufficient as security boundaries for agents because they lack hard isolation and do not define capabilities or authorities in the Dockerfile specification. |
|   6 | Running agents in privileged containers with access to the Docker socket is dangerous, as agents can exploit this to access host files or gain root access.                                   |
|   7 | Docker proposes the Sandbox Kit spec, an open-source standard built on OCI annotations to define agent capabilities and authority without creating a new format.                              |
|   8 | The spec is intended to be handed over to the CNCF and separates governance policies from the runtime, allowing for multiple conforming runtimes.                                             |
|   9 | Three components are required for secure agent management: the OCI workload, a language for defining boundary capabilities, and hard isolation to enforce the policy.                         |
|  10 | Docker SBX is a microVM-based runtime that implements the spec, featuring a private Docker engine and a networking proxy for secure outbound communication.                                   |
|  11 | The networking proxy enforces allow/deny rules and swaps sentinel credentials with real ones on outbound requests, preventing agents from accessing or leaking actual secrets.                |
|  12 | The Sandbox Kit spec defines approximately 22 capabilities, including network policies, credential requirements, SSH agent access, USB devices, and context files.                            |
|  13 | Kits are distributed as standard OCI images with annotations, allowing them to be scanned, verified, and managed using existing supply chain security tools.                                  |
|  14 | Mixins allow layering additional functionality, such as GitHub CLI or SSH signing, on top of a base agent workload to extend capabilities as needed.                                          |
|  15 | The spec supports granular lifecycle hooks, such as restricting network access to specific methods or paths during the agent installation phase.                                              |
|  16 | Deny rules always take precedence over allow rules, and blocked requests return a 403 error with a message informing the agent of the policy violation.                                       |
|  17 | The spec is framework-agnostic and supports various agent harnesses, including Claude, Codex, and GitHub Copilot, with over 260 kits available on Docker Hub.                                 |
|  18 | Annotations are stored in the registry metadata rather than the image file itself, meaning they are retrieved when pulling the image from the registry.                                       |
|  19 | The SBX ENV feature allows projects to ship a recipe file that automatically loads required kits, skills, and standards when developers start coding.                                         |
|  20 | Docker’s strategy is to keep the developer tooling and spec free while monetizing enterprise AI governance solutions for regulated industries.                                                |
|  21 | A Kubernetes runtime is planned but not yet available, with the current focus on optimizing the local developer experience.                                                                   |

# Video

[![Video thumbnail](https://img.youtube.com/vi/bGJ5NSg1Z5A/hqdefault.jpg)](https://www.youtube.com/watch?v=bGJ5NSg1Z5A)

[Watch on YouTube](https://www.youtube.com/watch?v=bGJ5NSg1Z5A)
