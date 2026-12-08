---
layout: default
title: "Welcome to Health Check Hell:... Regina Voloshin, Octopus Deploy & Dag Bjerre Andersen, Egmont"
nav_order: 184
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "This presentation by Argo CD maintainers Reggie and Doug addresses the lack of a universal standard for determining the health of Kubernetes custom resources, a challenge that has persisted since t..."
resource: "https://www.youtube.com/watch?v=-kutHryD7ZM"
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

This presentation by Argo CD maintainers Reggie and Doug addresses the lack of a universal standard for determining the health of Kubernetes custom resources, a challenge that has persisted since the mainstream adoption of Custom Resource Definitions in 2019.
The speakers explain that while built-in resources have clear health indicators, custom resources rely on inconsistent, often undocumented status fields, forcing tools like Argo CD, Crossplane, and Flux to implement fragmented, user-contributed health checks that are prone to error and duplication.
To illustrate the limitations of current single-dimensional health models, which often conflate reconciliation status with operational availability, Doug introduces "Cube Health," a prototype library that proposes a multi-dimensional approach covering availability, reconciliation, and lifecycle states.
The talk concludes by exploring potential ecosystem-wide solutions, including a shared health check library, a Kubernetes aggregated API service, or embedding health logic directly into Custom Resource Definitions via annotations, aiming to shift the burden of defining health from end users to resource maintainers and standardize how health is interpreted across the GitOps landscape.

# Main Points

|   # | Main point                                                                                                                                              |
| --: | ------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | The lack of a standard for custom resource health in Kubernetes forces users and tools to guess resource status.                                        |
|   2 | Built-in resources have clear health indicators, but custom resources lack universal vitals, requiring specific knowledge for each type.                |
|   3 | Argo CD relies on user-contributed Lua scripts to map custom resource statuses to its internal health model.                                            |
|   4 | Writing health checks is difficult because documentation is sparse, AI can hallucinate statuses, and contributors lack deep resource expertise.         |
|   5 | Current health checks are often incomplete, covering only a subset of possible states and requiring multiple contributions for full coverage.           |
|   6 | Tools like Flux, Crossplane, and Argo CD each implement their own health check mechanisms, leading to duplicated effort and inconsistency.              |
|   7 | The K8s Status standard exists but has low adoption because it requires maintainers to expose specific fields for it to work.                           |
|   8 | Single-dimensional health statuses are insufficient for users who need to distinguish between reconciliation failure and actual service unavailability. |
|   9 | A proposed solution called Cube Health splits status into three dimensions: availability, reconciliation, and lifecycle.                                |
|  10 | Cube Health is a prototype library that acts as a superset of K8s Status, allowing tools to display more granular health information.                   |
|  11 | One potential solution is a shared health check library maintained by custom resource maintainers for programmatic use by various tools.                |
|  12 | Another option is using a Kubernetes Aggregated API service to expose health status via standard Kubernetes API without modifying original resources.   |
|  13 | A preferred long-term solution involves custom resource maintainers writing health status directly into the resource status field.                      |
|  14 | An alternative approach suggests placing health check logic as annotations on the Custom Resource Definition for reuse by consumers.                    |
|  15 | Adoption of a new standard depends on whether it is driven by tool consumers or custom resource maintainers.                                            |
|  16 | The community is encouraged to contribute to the discussion and potential implementation of these health check standards.                               |

# Video

[![Video thumbnail](https://img.youtube.com/vi/-kutHryD7ZM/hqdefault.jpg)](https://www.youtube.com/watch?v=-kutHryD7ZM)

[Watch on YouTube](https://www.youtube.com/watch?v=-kutHryD7ZM)
