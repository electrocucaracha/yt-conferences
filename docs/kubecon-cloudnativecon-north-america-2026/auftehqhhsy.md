---
layout: default
title: "k8gb Is Growing up: Incubating Global Load Balancing for... Fabrizio Sgura, Veritas Automata"
nav_order: 291
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Fabrizio Sgura presents the journey of K8GB, a Kubernetes global load balancer, from a CNCF sandbox project to an incubating project."
resource: "https://www.youtube.com/watch?v=aUFtEHqHhsY"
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

Fabrizio Sgura presents the journey of K8GB, a Kubernetes global load balancer, from a CNCF sandbox project to an incubating project.
K8GB enables distributed global load balancing across clusters and regions using native Kubernetes resources, eliminating the need for a central management cluster or single control plane dependency.
The system supports various traffic strategies, including round robin, weighted round robin, failover, and geoIP routing, while leveraging CoreDNS and External DNS to coordinate health checks and DNS delegation.
Since its sandbox phase, K8GB has expanded Gateway API support, introduced a vendor-neutral API, and enhanced release maturity through OCI Helm registry migration and container image signing.
The project is increasingly relevant for emerging workloads such as AI inference, where it ensures global reachability and healthy regional selection, and for digital sovereignty, allowing users to maintain independence through distributed DNS solutions like self-hosted BIND.
Sgura concludes by inviting the community to join the CNCF Slack and contribute to the project’s continued growth and development.

# Main Points

|   # | Main point                                                                                                                                                                |
| --: | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | K8GB has transitioned from a CNCF sandbox project to an incubating project, marking a significant milestone in its development.                                           |
|   2 | The project provides global load balancing across Kubernetes clusters and regions using native Kubernetes resources without a central management cluster.                 |
|   3 | K8GB operates as a distributed system where each participating cluster makes its own decisions, eliminating single control plane dependencies.                            |
|   4 | Supported traffic strategies include round robin, weighted round robin, failover, and geoIP routing to direct clients based on various criteria.                          |
|   5 | DNS changes affect only new connections, meaning existing connections are not migrated, which is considered a strength of the system.                                     |
|   6 | The architecture relies on three key components: CoreDNS for answering queries, ExternalDNS for automating delegation, and the K8GB controller for coordinating strategy. |
|   7 | Clusters learn each other's health through DNS, allowing clients to resolve names and connect directly to healthy clusters without K8GB being in the data path.           |
|   8 | The solution is designed to work across cloud, on-premise, and hybrid environments, supporting integration with various DNS providers including BIND and Windows DNS.     |
|   9 | Since the sandbox phase, the project has expanded Gateway API support, introduced a vendor-neutral API, and added zone delegation for safer multi-cluster DNS management. |
|  10 | Release maturity has improved through OCI Helm registry migration and co-signed container image signing to enhance security and trustworthiness.                          |
|  11 | K8GB supports AI inference workloads by making open AI compatible endpoints globally reachable and selecting healthy regional backends via DNS failover.                  |
|  12 | Integration with Nvidia Dynamo allows K8GB to handle regional selection while Dynamo manages local worker selection using K-value aware routing.                          |
|  13 | The project supports digital sovereignty by enabling distributed DNS setups, allowing users to use self-hosted BIND for parent zones and delegation.                      |
|  14 | The community is actively growing, and contributors are invited to join the CNCF Slack channel to participate in the project's development.                               |

# Video

[![Video thumbnail](https://img.youtube.com/vi/aUFtEHqHhsY/hqdefault.jpg)](https://www.youtube.com/watch?v=aUFtEHqHhsY)

[Watch on YouTube](https://www.youtube.com/watch?v=aUFtEHqHhsY)
