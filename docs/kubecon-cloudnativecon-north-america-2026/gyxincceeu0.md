---
layout: default
title: "Four Resources, One Object: Surviving Gateway API After Ingress NGINX - Sitesh Pattanaik, AWS"
nav_order: 52
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Satish, an engineer working on Amazon EKS, presents a conference talk addressing the complexities of migrating from the retired Ingress Nginx to the Gateway API with Envoy Gateway."
resource: "https://www.youtube.com/watch?v=gYxInCceeu0"
youtube_stats:
  view_count: 0
  like_count: 6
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

Satish, an engineer working on Amazon EKS, presents a conference talk addressing the complexities of migrating from the retired Ingress Nginx to the Gateway API with Envoy Gateway.
He explains that a single Ingress object, which previously handled configuration via annotations, expands into four distinct resources in the Gateway API: HTTPRoute, SecurityPolicy, BackendTrafficPolicy, and ClientTrafficPolicy.
The core issue identified is that these resources reference each other by name without ownership or reverse links, leading to silent failures where policies may detach from routes or attach to incorrect targets if names are changed or resources are deleted.
To solve this "discoverability problem," the speaker demonstrates using Kube Resource Orchestrator (KRO) to define a Resource Graph Definition (RGD), which allows the platform team to manage the complex resource graph while the application team only defines a simple custom resource.
This approach ensures proper ordering, clear error reporting, and prevents orphaned policies, thereby making the migration to Gateway API more robust and maintainable.

# Main Points

|   # | Main point                                                                                                                                                                                     |
| --: | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | Ingress Nginx is scheduled for retirement in March 2026, prompting a migration to Gateway API and Envoy Gateway.                                                                               |
|   2 | Migrating from Ingress annotations to Gateway API often splits a single Ingress object into four distinct resources: HTTPRoute, SecurityPolicy, BackendTrafficPolicy, and ClientTrafficPolicy. |
|   3 | Gateway API policies attach to targets via name references without establishing ownership or reverse links, creating a risk of silent configuration drift.                                     |
|   4 | Envoy Gateway treats missing route references as non-errors, allowing policies to remain orphaned or detached without raising visible failures.                                                |
|   5 | Renaming an HTTPRoute can silently detach authentication policies, causing endpoints to fail open and bypass security controls.                                                                |
|   6 | Creating new routes with different hostnames can cause orphaned security policies to attach incorrectly, imposing unwanted authentication on new endpoints.                                    |
|   7 | Typos in gateway names for ClientTrafficPolicies result in silent attachment failures that are not clearly reported in controller logs.                                                        |
|   8 | Validity checks are performed per object, but correctness depends on the entire resource graph, a gap the Gateway API community leaves to tooling.                                             |
|   9 | The solution involves segregating ownership so the platform team defines the resource graph while the app team only specifies high-level parameters.                                           |
|  10 | Kube Resource Orchestrator (Krew) uses Resource Graph Definitions (RGDs) to template and manage the creation order of all related resources.                                                   |
|  11 | Krew ensures that policies are correctly attached to routes and gateways by monitoring status conditions and enforcing dependency ordering.                                                    |
|  12 | Using Krew prevents orphaned policies by managing the lifecycle of all four resources as a single unit, making breakages visible to the app team.                                              |
|  13 | This approach eliminates silent failures by surfacing errors, such as missing gateways or conflicting listeners, directly in the application status.                                           |
|  14 | While Krew is one solution, the core requirement is having an entity that manages the entire resource graph to ensure consistent ownership and attachment.                                     |

# Video

[![Video thumbnail](https://img.youtube.com/vi/gYxInCceeu0/hqdefault.jpg)](https://www.youtube.com/watch?v=gYxInCceeu0)

[Watch on YouTube](https://www.youtube.com/watch?v=gYxInCceeu0)
