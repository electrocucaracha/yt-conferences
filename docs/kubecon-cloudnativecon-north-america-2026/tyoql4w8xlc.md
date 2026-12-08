---
layout: default
title: "Standardized Yet Adaptable: How Nutanix is Evolving Cluster API with CAREN - Deepak Goel, Nutanix"
nav_order: 372
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Deepak Goyal, CTO of Cloud Native at Nutanix, introduces KAREN (Cluster API Runtime Extension from Nutanix) as a solution to the challenges of managing large-scale Kubernetes environments."
resource: "https://www.youtube.com/watch?v=TyoqL4w8Xlc"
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

Deepak Goyal, CTO of Cloud Native at Nutanix, introduces KAREN (Cluster API Runtime Extension from Nutanix) as a solution to the challenges of managing large-scale Kubernetes environments.
He traces the evolution of container orchestration from Mesos to Kubernetes, highlighting how Nutanix inherited a strong open-source DNA through its acquisition of D2IQ.
While Cluster API simplified lifecycle management through declarative resources, it led to "YAML sprawl" and fragile configurations when scaling to hundreds of clusters, even with the introduction of Cluster Classes.
KAREN addresses these issues by providing a Go-based implementation of the upstream Cluster API Runtime Extension Specification, allowing developers to write structured, reusable programmatic hooks instead of error-prone YAML patches.
This approach enables more robust management of components like CNI and CSI without requiring forks or complex template modifications, ultimately simplifying the operational complexity of enterprise Kubernetes deployments.

# Main Points

|   # | Main point                                                                                                                               |
| --: | ---------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | Deepak Goyal, CTO of Cloud Native at Nutanix, presents the evolution of Cluster API with Karen.                                          |
|   2 | The speaker has over a decade of experience in the container ecosystem, starting with Mesosphere and Mesos.                              |
|   3 | Mesos managed large-scale clusters with thousands of nodes and containers, solving complex distributed systems problems.                 |
|   4 | The company pivoted from Mesos to Kubernetes when it became the industry standard for container management.                              |
|   5 | The organization became a founding member of the CNCF and actively participated in forming the Kubernetes ecosystem.                     |
|   6 | The company evolved into D2IQ, handling complex enterprise environments with strict regulation and security requirements.                |
|   7 | D2IQ was acquired by Nutanix, bringing its open source and cloud native DNA to the new parent company.                                   |
|   8 | Nutanix continues to embrace an open source first approach in its cloud native initiatives.                                              |
|   9 | Cluster API simplifies Kubernetes lifecycle management by treating clusters as declarative Kubernetes resources.                         |
|  10 | Cluster API enables automation through GitOps but introduces a trade-off of YAML sprawl at scale.                                        |
|  11 | Managing tens or hundreds of clusters with standard Cluster API resources leads to difficult-to-manage configuration complexity.         |
|  12 | Cluster Class was introduced to improve efficiency by providing reusable templates and topologies for common configurations.             |
|  13 | Cluster Class allows custom logic in lifecycle operations through hooks for installing and upgrading add-ons like CNI and CSI.           |
|  14 | Writing custom logic in YAML patches and templates is fragile, error-prone, and difficult to manage.                                     |
|  15 | Karen stands for Cluster API Runtime Extension from Nutanix.                                                                             |
|  16 | Karen is a Go implementation of the upstream Cluster API Runtime Extension Specification.                                                |
|  17 | Karen brings programmatic Go hooks to Cluster API, replacing fragile YAML patches with structured, reusable code.                        |
|  18 | Karen allows management and configuration of components like CNI and CSI without forking or patching underlying Cluster Class templates. |

# Video

[![Video thumbnail](https://img.youtube.com/vi/TyoqL4w8Xlc/hqdefault.jpg)](https://www.youtube.com/watch?v=TyoqL4w8Xlc)

[Watch on YouTube](https://www.youtube.com/watch?v=TyoqL4w8Xlc)
