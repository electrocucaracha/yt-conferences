---
layout: default
title: "Crossplane - The Cloud Native Framework for Platform... Adam Wolfe Gordon & Jared Watts, Upbound"
nav_order: 144
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Jared and Adam, maintainers of the Crossplane project, present a session explaining how Crossplane extends Kubernetes to manage external infrastructure by allowing users to define custom platform A..."
resource: "https://www.youtube.com/watch?v=K1cDKsj6Y20"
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

Jared and Adam, maintainers of the Crossplane project, present a session explaining how Crossplane extends Kubernetes to manage external infrastructure by allowing users to define custom platform APIs.
They detail the architecture’s three layers: Composite Resource Definitions (XRDs) for user-facing abstractions, Compositions that use function pipelines to implement business logic, and Managed Resources that represent real-world cloud infrastructure.
The speakers introduce new features in the upcoming 2.5 release, including a simulation capability that allows users to preview changes across the composition and provider layers before applying them, and function-controlled deletion, which enables ordered cleanup and custom logic during resource removal.
Additionally, they discuss the migration from V1 to V2, noting that while V2 is backward compatible, a new proposal aims to automate the complex process of moving resources from cluster-scoped to namespace-scoped definitions.
Finally, they highlight the Model Plane project as a real-world example of how complex AI inference workloads are driving further improvements and feature development in the upstream Crossplane codebase.

# Main Points

|   # | Main point                                                                                                                                                         |
| --: | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
|   1 | Crossplane enables teams to define custom platform APIs, such as inference clusters, to abstract complex infrastructure for end users.                             |
|   2 | It extends Kubernetes to manage external resources by treating them as cloud-native control planes that reconcile desired and actual states.                       |
|   3 | The architecture consists of three layers: XRDs for API definitions, Compositions for business logic pipelines, and Managed Resources for external infrastructure. |
|   4 | XRDs define the user-facing API schema, while Compositions specify a pipeline of functions that generate the underlying resources.                                 |
|   5 | Functions in the composition pipeline can be written in various languages like Go, Python, or Rust and are executed via gRPC.                                      |
|   6 | Managed Resources represent external infrastructure as Kubernetes objects, with providers containing the controllers that reconcile them.                          |
|   7 | A new Simulations feature in the Crossplane CLI allows users to preview changes at the XR, managed resource, and provider levels before applying them.             |
|   8 | Simulations help identify potential issues, such as resources requiring replacement rather than in-place updates, enhancing confidence in deployments.             |
|   9 | Function-controlled deletion is a new feature that allows the function pipeline to execute during resource deletion to handle cleanup and ordering.                |
|  10 | Deletion policies include background (default), foreground (children deleted first), and pipeline (functions manage the deletion sequence).                        |
|  11 | Pipeline deletion enables complex cleanup tasks, such as running database backups, before resources are permanently removed.                                       |
|  12 | Crossplane V2 is backward compatible with V1 resources, so migration is optional but recommended for namespace scoping and tenancy boundaries.                     |
|  13 | The Crossplane 1.20 release reaches end-of-life with the upcoming 2.5 release, urging users to upgrade to V2 for continued support.                                |
|  14 | A proposed migration controller aims to safely orchestrate the transition of resource identity from V1 to V2 to prevent data loss or duplication.                  |
|  15 | The Model Plane project, built on Crossplane for AI inference fleet management, has driven significant upstream improvements and bugfixes.                         |
|  16 | The Crossplane community encourages engagement through GitHub and Slack to contribute to the project's development and ecosystem.                                  |

# Video

[![Video thumbnail](https://img.youtube.com/vi/K1cDKsj6Y20/hqdefault.jpg)](https://www.youtube.com/watch?v=K1cDKsj6Y20)

[Watch on YouTube](https://www.youtube.com/watch?v=K1cDKsj6Y20)
