---
layout: default
title: "OpenChoreo: Developer Platform for Both Humans and Agents - Sameera Jayasoma, WSO2"
nav_order: 277
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Samir from WSO2 presents OpenChoreo, a CNCF project designed to address the maintainability and complexity challenges inherent in modern platform engineering."
resource: "https://www.youtube.com/watch?v=c76zrfPJhHs"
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

Samir from WSO2 presents OpenChoreo, a CNCF project designed to address the maintainability and complexity challenges inherent in modern platform engineering.
As agents increasingly become primary users of applications, the traditional "messy middle" of scattered glue code poses significant risks, including inefficient token consumption and unguarded exposure of underlying tools.
OpenChoreo solves this by introducing a central control plane that provides high-level abstractions and guarded options, effectively shielding both developers and agents from unnecessary complexity.
The architecture organizes various components into distinct planes, including data, observability, and workflow planes, all accessible through an experience plane that supports portals, CLIs, and agents.
Additionally, the project offers a built-in Backstage portal and provides guidance on treating agents as special workloads within Kubernetes clusters, while encouraging organizations to either adopt its reference architecture or integrate their existing stacks.

# Main Points

|   # | Main point                                                                                                                           |
| --: | ------------------------------------------------------------------------------------------------------------------------------------ |
|   1 | Samir from WSO2 presents OpenChoreo, a project focused on abstracting complexity for developers and agents.                          |
|   2 | Platform engineering hype peaked in 2024 and has settled by 2026, indicating the field is here to stay.                              |
|   3 | Agents are becoming primary users of applications, driving new patterns and architectures in platform engineering.                   |
|   4 | Existing developer platforms face maintainability challenges due to glue code scattered across portals and pipelines.                |
|   5 | Exposing underlying tool complexity to developers and agents leads to inefficiencies, such as agents burning tokens in loops.        |
|   6 | Higher-level abstractions with guarded options are preferred over unguarded access to underlying tools for agent efficiency.         |
|   7 | OpenChoreo helps platform engineers build internal developer platforms using reference architectures and patterns.                   |
|   8 | OpenChoreo is a CNCF project, donated in January and released as GA in April, after years of background development.                 |
|   9 | The architecture includes a control plane that acts as a middleware abstraction layer over underlying platform tooling.              |
|  10 | Data planes provide abstractions over Kubernetes clusters, allowing integration of existing workloads and clusters.                  |
|  11 | Observability and workflow planes integrate existing observability stacks and workflows into the OpenChoreo ecosystem.               |
|  12 | The experience plane hosts portals, CLI users, and agents, serving as the interface layer for platform users.                        |
|  13 | High-level concepts in the control plane are defined by the OpenChoreo codebase and are extensible for organizational customization. |
|  14 | APIs and MCP services within the control plane understand and manage these abstractions.                                             |
|  15 | Agents are treated as special workloads in Kubernetes clusters due to their unpredictability and ability to run unverified code.     |
|  16 | New projects like agent sandbox and agent substrate address the unique requirements of running agents as workloads.                  |
|  17 | OpenChoreo includes a built-in Backstage portal, though users can also connect their preferred portal solutions.                     |
|  18 | Users can adopt the OpenChoreo architecture, integrate existing stacks, or start fresh with the platform.                            |
|  19 | The team offers project pavilion sessions for discussions and encourages users to star the project if interested.                    |

# Video

[![Video thumbnail](https://img.youtube.com/vi/c76zrfPJhHs/hqdefault.jpg)](https://www.youtube.com/watch?v=c76zrfPJhHs)

[Watch on YouTube](https://www.youtube.com/watch?v=c76zrfPJhHs)
