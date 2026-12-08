---
layout: default
title: "ServiceEntry Visibility: Tomorrow's ServiceEntry, Today - Ian Rudie, Solo.io"
nav_order: 22
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Ian Rudy, a networking and zTunnel maintainer for Istio, introduces a new feature called Service Entry Visibility to address the security and scalability challenges of Service Entries in the ambien..."
resource: "https://www.youtube.com/watch?v=8HH-QGwIqTc"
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

Ian Rudy, a networking and zTunnel maintainer for Istio, introduces a new feature called Service Entry Visibility to address the security and scalability challenges of Service Entries in the ambient data plane.
He explains that traditional methods like `exportTo` are ineffective for zTunnel because pruning configuration increases proxy config size and complicates service matching, leaving users with only validation or trust-based models.
To solve this, Istio now allows mesh administrators to centrally control whether Service Entries have cluster-wide or namespace-only visibility at install or upgrade time, eliminating the need for external webhooks or user compliance.
This approach avoids introducing new custom resources that could retroactively change existing semantics, instead providing a flexible API that currently matches namespaces but is designed for future extensions.
Ultimately, Service Entry Visibility enables safer self-service and multi-tenancy by allowing administrators to dictate global publishing permissions without relying on individual user behavior.

# Main Points

|   # | Main point                                                                                                                                                                                                                   |
| --: | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | Service Entry is a powerful Istio feature that is potentially dangerous due to its global impact on service discovery, which complicates self-service.                                                                       |
|   2 | Existing methods to segment Service Entry discoverability, such as exportTo and Sidecar resources, rely on an opt-in model where users must actively defend their namespaces or trust others to configure exports correctly. |
|   3 | Implementing strict validation for exportTo compliance often requires external webhooks, which adds operational complexity and only applies to the sidecar data plane.                                                       |
|   4 | The ambient data plane architecture is designed for efficiency with compact WDS config, and because zTunnel acts as a node proxy, pruning configuration based on exportTo affects all workloads on that node.                |
|   5 | Attempting to implement exportTo for the ambient data plane would increase proxy config size and drastically complicate and slow down service matching in zTunnel, which is a performance-critical hot path.                 |
|   6 | Prototyping exportTo support for the ambient data plane resulted in unbounded config growth and poor performance, leading the team to reject this approach.                                                                  |
|   7 | Istio introduced a new feature called Service Entry Visibility to address these issues without creating new custom resources or retroactively changing existing resource semantics.                                          |
|   8 | Service Entry Visibility allows mesh administrators to control whether a Service Entry has full cluster visibility or namespace-only visibility at install or upgrade time.                                                  |
|   9 | This feature centralizes control by allowing mesh owners to dictate who can publish globally, eliminating the need for users to maintain correct exportTo settings or for administrators to rely on external validation.     |
|  10 | The current implementation uses a namespace matcher to determine visibility scope, but the API is designed to be flexible for future extensions with additional matchers.                                                    |
|  11 | A potential future matcher could allow global publishing if the namespace name is included in the hostname and an auto-allocated VIP is used, creating a shape similar to a Kubernetes service.                              |
|  12 | Service Entry Visibility enables saner self-service and multi-tenancy for the powerful Service Entry resource by removing the burden of trust and validation from individual users.                                          |
|  13 | Users are encouraged to provide feedback on potential future matchers and ideas for the feature through Slack, GitHub issues, or other channels for contacting Istio maintainers.                                            |

# Video

[![Video thumbnail](https://img.youtube.com/vi/8HH-QGwIqTc/hqdefault.jpg)](https://www.youtube.com/watch?v=8HH-QGwIqTc)

[Watch on YouTube](https://www.youtube.com/watch?v=8HH-QGwIqTc)
