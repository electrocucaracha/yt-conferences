---
layout: default
title: "N Clusters, One kubectl: Multi-Cluster That Just... Anne Lau, Salesforce & Scott Brimhall, NVIDIA"
nav_order: 163
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: Salesforce and NVIDIA presented a solution to enhance resilience in their HyperForce public cloud architecture by enabling Kubernetes workloads to operate across multiple clusters.
resource: "https://www.youtube.com/watch?v=uus-fTsYsGE"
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

Salesforce and NVIDIA presented a solution to enhance resilience in their HyperForce public cloud architecture by enabling Kubernetes workloads to operate across multiple clusters.
The core challenge was maintaining the existing developer experience and single-cluster contract for thousands of engineering teams while protecting the business from the high recovery times associated with losing an entire cluster.
To achieve this, they adopted Open Cluster Management (OCM) and developed a smart routing proxy called "Workload API," which allows standard `kubectl` commands to interact with multi-cluster deployments as if they were a single entity.
This system uses Manifest Work Replica Sets (MWRS) to manage workloads, aggregating read responses from multiple clusters and directing write operations to the hub cluster for propagation, thereby ensuring near-zero recovery time objectives.
Crucially, the solution requires no changes to client-side configurations or CI/CD pipelines, as the proxy handles the complexity of multi-cluster routing, credential passing, and concurrency control server-side, allowing users to continue using standard Kubernetes tools and Helm charts without modification.

# Main Points

|   # | Main point                                                                                                                                                           |
| --: | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | Salesforce HyperForce operates over 2,000 Kubernetes clusters, requiring resilience beyond single-cluster failures for critical services.                            |
|   2 | The solution uses Open Cluster Management (OCM) with Manifest Work Replica Sets (MWRS) to treat clusters like nodes for load balancing and failover.                 |
|   3 | A custom Workload API acts as a smart routing proxy that passes Kubernetes API calls to the correct cluster without reimplementing the API server.                   |
|   4 | The architecture maintains the existing developer contract by keeping a single kubeconfig and standard kubectl workflows, hiding multicluster complexity from users. |
|   5 | Read operations like list and get fan out to all managed clusters, aggregating responses with an optional origin column to identify source clusters.                 |
|   6 | For get commands, the MWRS spec serves as the source of truth, displaying status conditions to indicate if individual cluster deployments are out of sync.           |
|   7 | Managed writes such as patch and put target the hub cluster's MWRS, allowing the OCM controller to propagate changes to managed clusters.                            |
|   8 | Concurrency control uses the MWRS parent resource version to prevent stale overrides when multiple resources are owned by the same MWRS.                             |
|   9 | Put and patch operations trigger a dry run on a managed cluster to surface validation errors immediately to the client before applying changes to the MWRS.          |
|  10 | Interactive commands like logs and exec route directly to the specific managed cluster hosting the target pod, maintaining open connections.                         |
|  11 | The system does not store credentials server-side; instead, it passes existing client tokens through the proxy to the respective clusters.                           |
|  12 | Stateful workloads are not currently supported in this multicluster setup, which focuses on stateless microservices.                                                 |
|  13 | The solution is not currently open source, but the team is exploring contributions to the OCM project.                                                               |
|  14 | Metrics for availability and recovery time are planned for tier-one services, utilizing standard telemetry and chaos testing.                                        |
|  15 | The hub cluster is currently single, with multi-hub support planned for long-term disaster recovery and high availability.                                           |

# Video

[![Video thumbnail](https://img.youtube.com/vi/uus-fTsYsGE/hqdefault.jpg)](https://www.youtube.com/watch?v=uus-fTsYsGE)

[Watch on YouTube](https://www.youtube.com/watch?v=uus-fTsYsGE)
