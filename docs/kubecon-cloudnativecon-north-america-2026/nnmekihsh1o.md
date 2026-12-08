---
layout: default
title: "Multicluster AMA: The Community... August Simonelli, Laura Lorenz, Liqian Luo & Trevor Swanson"
nav_order: 360
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "This multi-cluster AMA session, moderated by August Seminelli, features panelists Laura LeShaun (SIG Multi-cluster), Trevor Swanson (Evernorth/Cigna), and Li Shem (Azure Kubernetes Service) discuss..."
resource: "https://www.youtube.com/watch?v=NnMEKihSh1o"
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

This multi-cluster AMA session, moderated by August Seminelli, features panelists Laura LeShaun (SIG Multi-cluster), Trevor Swanson (Evernorth/Cigna), and Li Shem (Azure Kubernetes Service) discussing the challenges of managing multiple Kubernetes clusters.
The conversation highlights common pain points such as configuration drift, increasing operational toil, and the difficulty of maintaining compliance and security across diverse environments.
Panelists emphasize the importance of adopting intent-based, policy-driven approaches and leveraging upstream APIs like the Multi-cluster Services API and Cluster Inventory API to standardize management and reduce bespoke solutions.
They also address the role of AI, agreeing that while it excels at troubleshooting and observation, it should not be used for arbitrary cluster mutations to maintain deterministic and consistent states.
Finally, the panel advises organizations to build loosely coupled architectures that are ready for change, ensuring that no single cluster becomes a critical dependency, thereby facilitating easier scaling and maintenance.

# Main Points

|   # | Main point                                                                                                                                              |
| --: | ------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | The session is a multi-cluster AMA featuring panelists from Red Hat, Evernorth, and Azure Kubernetes Service.                                           |
|   2 | Panelists identify key challenges including configuration drift, increasing operational toil, and maintaining security compliance during updates.       |
|   3 | SIG Multi-cluster focuses on developing standard APIs for service discovery, workload placement, and cluster inventory management.                      |
|   4 | Trevor Swanson advises building for a fleet of one by using labels and policy-based intent from the start to avoid bespoke configurations.              |
|   5 | GitOps is suitable for static scheduling needs but insufficient for advanced dynamic requirements like GPU topology and capacity awareness.             |
|   6 | Community efforts are evolving toward standardized placement APIs to unify multi-cluster scheduling solutions.                                          |
|   7 | Organizations manage cluster updates by grouping clusters by labels and using banded approaches with canaries and health gates.                         |
|   8 | Azure implements upgrade gates and smoke tests to ensure application stability during cluster updates.                                                  |
|   9 | There is a growing need for standardized abstractions that allow developers to request compute resources without managing cluster specifics.            |
|  10 | Standardizing multi-cluster solutions is complex due to diverse requirements, so the community favors composable building blocks over monolithic tools. |
|  11 | Kubernetes maturity has improved fleet management through APIs that allow dynamic cluster creation and node scaling across clouds.                      |
|  12 | AI is primarily used for observing clusters, troubleshooting, and finding configuration drift rather than for direct cluster mutation.                  |
|  13 | Declarative approaches are preferred over AI-driven mutations to ensure consistency and avoid undeterministic outcomes.                                 |
|  14 | Monitoring tools vary, with some organizations using proprietary solutions while others rely on open-source tools like Prometheus and Grafana.          |
|  15 | SIG Multi-cluster maintains close relationships with other SIGs, such as SIG Network, to address multi-cluster ingress and network policies.            |
|  16 | Advice for multi-cluster adoption includes distinguishing between managing many clusters and applications crossing clusters.                            |
|  17 | Teams should remain ready for change by keeping architectures loosely coupled to accommodate new APIs and vendor solutions.                             |
|  18 | A best practice is to ensure users do not depend on specific clusters by designing systems that can tolerate cluster deletion during maintenance.       |

# Video

[![Video thumbnail](https://img.youtube.com/vi/NnMEKihSh1o/hqdefault.jpg)](https://www.youtube.com/watch?v=NnMEKihSh1o)

[Watch on YouTube](https://www.youtube.com/watch?v=NnMEKihSh1o)
