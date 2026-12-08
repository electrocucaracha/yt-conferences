---
layout: default
title: "From Disk to Defense: Kubernetes Admission... Anish Ramasekar, Microsoft & Benjamin Elder, Google"
nav_order: 159
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Anish and Ben, software engineers from Microsoft and Google, present a new Kubernetes feature called manifest-based admission control, designed to solve security gaps in managed clusters where plat..."
resource: "https://www.youtube.com/watch?v=gN7vWn5YRRg"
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

Anish and Ben, software engineers from Microsoft and Google, present a new Kubernetes feature called manifest-based admission control, designed to solve security gaps in managed clusters where platform guardrails are vulnerable to deletion by users with cluster admin privileges.
They explain that traditional methods like RBAC, admission plugins, or reconcilers fail to prevent outages because policies remain accessible via the Kubernetes API, allowing them to be pruned or deleted during routine operations like Helm upgrades.
The proposed solution moves admission policies out of the API and onto the local disk as static files, similar to static pods, making them invisible to the REST API and thus undeletable by users or GitOps tools.
This approach ensures policies are active from the first request, can protect themselves and webhook configurations, and supports hot reloading without breaking the API server if invalid configurations are detected.
The feature, which is beta in Kubernetes 1.37, requires specific file naming conventions and directory structures, and while it offers robust protection, it has limitations such as the inability to use API-dependent parameters like service accounts or parameter references.

# Main Points

|   # | Main point                                                                                                                                                                                                         |
| --: | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
|   1 | Anish and Ben from Microsoft and Google present manifest-based admission control, a feature designed to protect cluster guardrails from accidental deletion by users with cluster admin rights.                    |
|   2 | The core problem is that standard Kubernetes admission policies are API objects, making them vulnerable to deletion or pruning by GitOps tools or users, which can cause outages before reconcilers restore them.  |
|   3 | Common workarounds like RBAC restrictions, API server patches, or reconcilers fail because RBAC is additive, patches require maintenance, and reconcilers have a time gap during which the cluster is unprotected. |
|   4 | The solution moves admission policies out of the API and onto the disk as static manifests, similar to static pods, making them invisible to the REST API and thus undeletable by users.                           |
|   5 | This feature is available in Kubernetes 1.37 as beta and default-on, with alpha support in 1.36, and requires the feature gate manifest-based-admission-control-config.                                            |
|   6 | Static policies are loaded at API server startup before serving requests, eliminating the bootstrap window and ensuring they are active immediately.                                                               |
|   7 | Configuration involves adding a static-manifest-directory field to the admission configuration, pointing to an absolute path where policy files are stored.                                                        |
|   8 | Policy files must be named with the suffix .static.k8s.io, and each plugin type (VAP, MAP, webhooks) should reside in its own directory to prevent startup failures.                                               |
|   9 | Static policies can guard admission configuration itself, including webhook configurations, which REST policies cannot protect due to self-referential exemptions.                                                 |
|  10 | A key use case is preventing the deletion of protected policies by using a static policy that denies updates or deletions of objects labeled with a protection marker.                                             |
|  11 | Static policies cannot use parameter references, service accounts, or trust bundles because these depend on the API, which is not yet available during boot.                                                       |
|  12 | At startup, the API server strictly validates static policies and crashes if any are invalid, ensuring that broken configurations do not result in unprotected clusters.                                           |
|  13 | At runtime, policies can be hot-reloaded using filesystem notifications or a one-minute polling fallback, with atomic swaps ensuring that invalid updates do not break the API server.                             |
|  14 | Users should perform atomic file writes, such as writing to a temporary file and renaming it, to avoid partial reads during reloads.                                                                               |
|  15 | The feature is intended for cluster providers or platform teams managing the control plane, not for end users on fully managed services like EKS or GKE.                                                           |
|  16 | Lifecycle management of these on-disk policies is left to the cluster provisioner, as Kubernetes does not provide built-in mechanisms for managing static files.                                                   |
|  17 | Feedback is encouraged to help graduate the feature to GA, with ordering of manifests planned for Kubernetes 1.38.                                                                                                 |

# Video

[![Video thumbnail](https://img.youtube.com/vi/gN7vWn5YRRg/hqdefault.jpg)](https://www.youtube.com/watch?v=gN7vWn5YRRg)

[Watch on YouTube](https://www.youtube.com/watch?v=gN7vWn5YRRg)
