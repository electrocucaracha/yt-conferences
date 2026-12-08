---
layout: default
title: "The Next Era of Kubernetes... Rashmi Gottipati, Jordan Keister, Attila Mészáros & Joe Lanford"
nav_order: 138
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "The presentation covers significant updates to the Java Operator SDK, highlighting the introduction of read cache after write consistency to resolve eventual consistency issues in controllers, alon..."
resource: "https://www.youtube.com/watch?v=fpWj_nbppYc"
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

The presentation covers significant updates to the Java Operator SDK, highlighting the introduction of read cache after write consistency to resolve eventual consistency issues in controllers, along with informer pools to reduce memory usage and event filtering to minimize unnecessary reconciliation cycles.
Additionally, the SDK now supports Java virtual threads for improved efficiency, enhanced observability through MDC context loggers and Micrometer metrics, and built-in configuration loaders for standalone usage.
The discussion then shifts to the Operator Lifecycle Manager (OLM), which has evolved from managing only custom operators to handling arbitrary Kubernetes resources and Helm content, reflecting a broader vision of resource lifecycle management.
OLM V1 simplifies the installation process by reducing required resources from four to one, removing the need for dedicated service accounts and RBACs in favor of standard Kubernetes access controls, and introducing a Cluster Extension API that aligns with package manager mental models.
Future developments include support for Helm charts with deterministic rendering, improved OCI-based catalogs, and migration tooling to transition existing V0 deployments to the new V1 framework, all while maintaining compatibility with the existing ecosystem.

# Main Points

|   # | Main point                                                                                                                                                                                 |
| --: | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
|   1 | The Java Operator SDK introduced read cache after write consistency to resolve eventual consistency issues in informer caches by using a temporary overlay cache for updated resources.    |
|   2 | Event filtering was implemented to suppress reconciliation cycles triggered by the controller's own updates, improving efficiency and reducing noisy reconciliations.                      |
|   3 | Informer pools were added to share informers across multiple controllers with identical resource scopes, lowering memory consumption and API server connections.                           |
|   4 | The observability stack was enhanced with MDC context loggers, a refined Micrometer metrics API, and a generic Grafana dashboard for local testing.                                        |
|   5 | Support for Java virtual threads is being introduced to provide an unbounded thread pool for reconciliation cycles, offering better efficiency than traditional threads.                   |
|   6 | An event recorder API was added to simplify the production of events for custom resources.                                                                                                 |
|   7 | Support for Kubernetes shard selectors was added to enable controller sharding, and configuration loaders were included for standalone usage without frameworks like Spring or Quarkus.    |
|   8 | OLM is evolving from an operator-centric tool to a general resource lifecycle manager that handles arbitrary resource bundles and Helm content.                                            |
|   9 | The compatibility strategy ensures that existing OLM V0 content continues to work in the V1 environment while OLM manages the projection and deployment of these bundles.                  |
|  10 | OLM V1 design addresses V0 pain points such as CRD upgrade coupling and flawed namespace-local visibility by leveraging cluster-scoped CRDs and a package manager mental model.            |
|  11 | Installation has been simplified by removing the need for dedicated service accounts and RBAC resources, relying instead on the controller's service account and standard Kubernetes RBAC. |
|  12 | Users can now choose between user-managed namespaces, where OLM does not delete the namespace upon uninstall, and OLM-managed namespaces, which cascade deletion.                          |
|  13 | Phase gates have been implemented to provide transparency into the installation process, allowing for readiness checks and custom validation steps defined by operator teams.              |
|  14 | A new Cluster Object Deployment API is being used to manage the progression of phases for resources that need to reach maturity before being deployed with cluster scope.                  |
|  15 | Migration tooling is available to move existing deployments, catalogs, and operators from OLM V0 to V1, providing a smooth workflow to identify potential issues.                          |
|  16 | Direct bundle install capabilities allow users to deploy registry V1 bundles by specifying an OCI image reference, bypassing catalog resolution and upgrade management.                    |
|  17 | Future plans include Helm chart support with deterministic rendering to avoid non-deterministic template functions and potential infinite loops during reconciliation.                     |
|  18 | OLM aims to improve catalog performance by reducing duplicated metadata and supporting heterogeneous catalogs with multiple bundle formats.                                                |
|  19 | A shared library for OLM primitives is being developed to allow CLIs, UIs, and controllers to reuse core logic for pulling images, resolving catalogs, and converting bundles.             |
|  20 | OLM differentiates itself from GitOps tools like Argo CD and Flux by acting as a package manager with a declarative Cluster Extension API for version pinning and repository management.   |

# Video

[![Video thumbnail](https://img.youtube.com/vi/fpWj_nbppYc/hqdefault.jpg)](https://www.youtube.com/watch?v=fpWj_nbppYc)

[Watch on YouTube](https://www.youtube.com/watch?v=fpWj_nbppYc)
