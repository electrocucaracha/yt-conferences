---
layout: default
title: "You Don’t Have to Choose: Argo and Flux Are... Emily Chen, Akuity  & Leigh Capili, ControlPlane"
nav_order: 235
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Emily and Lee, representing Acuity and Control Plane respectively, present a collaborative overview of how Argo CD and Flux can effectively coexist within the same Kubernetes environment."
resource: "https://www.youtube.com/watch?v=WFWO23libig"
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

Emily and Lee, representing Acuity and Control Plane respectively, present a collaborative overview of how Argo CD and Flux can effectively coexist within the same Kubernetes environment.
They explain that while Argo CD prioritizes developer experience and application visibility, Flux focuses on security, performance, and extensibility for fleet management, allowing organizations to leverage the strengths of both tools.
The speakers demonstrate practical integration patterns, such as using Flux to bootstrap Argo CD and employing Cargo to promote Flux-managed resources across environments, highlighting that Argo CD natively supports Flux health checks to provide a unified view of application status.
Through live demos, they illustrate how metadata and health statuses bubble up from Flux controllers to Argo CD, enabling developers to see degraded states caused by issues like unsigned Helm charts, while also showcasing Cargo’s ability to orchestrate promotions directly through GitOps workflows.
The session concludes with a discussion on standardizing health check conventions across the GitOps ecosystem, emphasizing that healthy competition and collaboration between these mature projects ultimately benefit the community by offering flexible, composable solutions for diverse operational needs.

# Main Points

|   # | Main point                                                                                                                        |
| --: | --------------------------------------------------------------------------------------------------------------------------------- |
|   1 | Emily is a Solutions Engineer at Acuity, the company created by the developers of Argo CD.                                        |
|   2 | Lee is a Flux maintainer and consultant at Control Plane, which stewards the Flux project.                                        |
|   3 | Both Argo CD and Flux are graduated, mature projects built on the Open GitOps standard.                                           |
|   4 | Argo CD prioritizes developer experience, offering a visual UI, resource trees, and self-service capabilities.                    |
|   5 | Flux prioritizes security, performance, and extensibility, treating resources as modular Kubernetes components.                   |
|   6 | Argo CD uses App Projects for tenancy and Argo Rollouts for progressive delivery.                                                 |
|   7 | Flux uses distinct resource kinds for Git, OCI, and Helm, with Flux Operator adding features like resource sets.                  |
|   8 | Argo CD natively supports Flux health checks, allowing Flux resource status to bubble up to Argo applications.                    |
|   9 | Flux Helm Controller uses the real Helm SDK, ensuring standard Helm history and behavior for charts.                              |
|  10 | A common pattern involves using Flux for fleet management and cluster add-ons while using Argo CD for developer applications.     |
|  11 | Cargo is an open-source promotion tool that orchestrates deployments across environments using any CD tool, including Flux.       |
|  12 | The demo environment uses Flux to bootstrap Argo CD, Argo Rollouts, and Cargo via a local Git and OCI repository.                 |
|  13 | Flux Mirror is used to pull Helm charts into an OCI repository, providing governance and resilience against upstream changes.     |
|  14 | In one demo, an unsigned OCI artifact caused a Flux health check failure that propagated to the Argo CD UI as a degraded state.   |
|  15 | Recovering the state involved pushing a signed chart, which updated the Helm history and restored health status in Argo.          |
|  16 | Cargo can promote Flux Helm releases across multiple clusters, committing changes directly to Git for Flux to pick up.            |
|  17 | Cargo currently only implements an Argo Application checker and does not natively read KStatus-compliant resources like Flux.     |
|  18 | A proposal exists to implement a KStatus checker in Cargo to improve compatibility with Flux and other standard-compliant tools.  |
|  19 | Flux can read Argo CD status using custom Lua scripts, though this is not shipped by default in Flux.                             |
|  20 | Both projects encourage standardization of health checks and status conditions to improve interoperability.                       |
|  21 | Flux Operator is an open-source tool from Control Plane used for experiments and enterprise features.                             |
|  22 | The speakers emphasize that healthy competition and collaboration between Argo and Flux communities benefit the GitOps ecosystem. |
|  23 | GitOps is ultimately about people and processes, not just the specific tools used for deployment.                                 |

# Video

[![Video thumbnail](https://img.youtube.com/vi/WFWO23libig/hqdefault.jpg)](https://www.youtube.com/watch?v=WFWO23libig)

[Watch on YouTube](https://www.youtube.com/watch?v=WFWO23libig)
