---
layout: default
title: "Not Just for Infrastructure: Rebuilding an... Artur Wierzbicki & Stephanie Hingtgen, Grafana Labs"
nav_order: 33
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Grafana Labs undertook a three-year architectural re-architecture to address scalability and extensibility challenges by embedding Kubernetes patterns directly into the Grafana core, rather than ru..."
resource: "https://www.youtube.com/watch?v=BkTR2D7mCCA"
youtube_stats:
  view_count: 0
  like_count: 4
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

Grafana Labs undertook a three-year architectural re-architecture to address scalability and extensibility challenges by embedding Kubernetes patterns directly into the Grafana core, rather than running Grafana on Kubernetes.
The team initially validated this approach with the SLO product, utilizing Custom Resource Definitions (CRDs) and controllers to manage desired states, before migrating critical resources like dashboards and playlists to a unified storage layer.
To accommodate Grafana’s specific needs, they replaced standard Kubernetes components such as etcd with a custom Unified Storage solution and implemented a bespoke authorization service to support folder-based access models, while also introducing secure value objects for encrypted secrets.
Although the migration faced significant hurdles, including a major incident requiring a release rollback due to conflicting migration patterns, the team successfully replaced Kubernetes API aggregation with a custom router to handle high-traffic query workloads more efficiently.
This strategic adoption of Kubernetes API patterns, versioning, and validation mechanisms has resulted in a consistent, scalable platform that simplifies plugin development, enables out-of-the-box tooling like Git Sync and Terraform, and provides a robust foundation for future AI-driven feature development.

# Main Points

|   # | Main point                                                                                                                                                            |
| --: | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | Grafana Labs embedded Kubernetes components into its backend to solve issues with organic growth, complex plugin development, and singleton architecture limitations. |
|   2 | The migration aimed to standardize APIs, enable code-as-config, simplify plugin creation, and support multi-tenancy for Grafana Cloud.                                |
|   3 | Kubernetes patterns were chosen for their version schemas, CRDs, namespaces, and API groups, allowing teams to own independent API servers.                           |
|   4 | The initial experiment involved Grafana SLO, using a controller pattern to reconcile desired states for dashboards and alerts.                                        |
|   5 | The internal platform, Cloudera Platform, used a bare-bones Kubernetes API server with CockroachDB and Kine instead of etcd.                                          |
|   6 | Migrating dashboards required replacing Kubernetes storage with Unified Storage to handle complex list requests and pagination.                                       |
|   7 | Unified Storage uses a resource table and history table to support universal trash bins and version history across all databases.                                     |
|   8 | A dual-writer approach and translation layer were used to migrate data from legacy tables to the new storage while maintaining API compatibility.                     |
|   9 | Custom authorization services were built to support Grafana's folder-based access model, as Kubernetes namespaces did not fit the required URL stability.             |
|  10 | Dashboard V2 development became possible due to Kubernetes API server conversion functions for schema migrations.                                                     |
|  11 | Git Sync required a secure value object to encrypt secrets, preventing base64 decoding of tokens in repository objects.                                               |
|  12 | A major incident during Dashboard V1 release caused dashboard reversion due to conflicting migration patterns, leading to a release pull.                             |
|  13 | Lessons learned include the importance of chaos testing feature flags, cleaning up legacy code, and using black-box end-to-end testing.                               |
|  14 | Non-CRUD functionalities like querying were handled using custom routes attached to API groups rather than standard CRUD operations.                                  |
|  15 | Kubernetes API aggregation was replaced with a custom Grafana router to reduce load and avoid cascading failures in large deployments.                                |
|  16 | The migration took approximately three years and resulted in consistent APIs, free tooling like Git Sync and Terraform, and improved AI integration consistency.      |
|  17 | Developers do not need to be Kubernetes experts to add APIs, as the platform hides internal complexity.                                                               |
|  18 | The code for these implementations is available in the open-source Grafana Core repository.                                                                           |

# Video

[![Video thumbnail](https://img.youtube.com/vi/BkTR2D7mCCA/hqdefault.jpg)](https://www.youtube.com/watch?v=BkTR2D7mCCA)

[Watch on YouTube](https://www.youtube.com/watch?v=BkTR2D7mCCA)
