---
layout: default
title: "SIG-Multicluster Intro and Deep Dive - Laura Lorenz, Independent & Stephen Kitt, Red Hat"
nav_order: 62
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "SIG Multi-cluster focuses on solving challenges associated with managing and building applications across multiple Kubernetes clusters, addressing needs such as multi-tenancy, redundancy, and capac..."
resource: "https://www.youtube.com/watch?v=jgAAx20QyNY"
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

SIG Multi-cluster focuses on solving challenges associated with managing and building applications across multiple Kubernetes clusters, addressing needs such as multi-tenancy, redundancy, and capacity.
The SIG develops high-level, composable APIs including Cluster Inventory for credential management, the About API for cluster self-representation, the Work API for workload distribution, and the MCS API for cross-cluster service discovery.
Recent updates include the publication of modular credential plugins for Cluster Inventory, a decision to make the Cluster Profile resource namespace-scoped to improve trust boundaries, and the ongoing graduation of the MCS API to V1, which now supports features like dual-stack and traffic distribution.
Additionally, user research conducted by the SIG highlights significant pain points in multi-cluster operations, particularly regarding manual intervention in deployment validation, fragmented tooling, and the complexity of troubleshooting across diverse cluster environments.
The team encourages community participation through SIG calls, contributing to conformance suites and documentation, and engaging in user interviews to further refine these APIs based on real-world feedback.

# Main Points

|   # | Main point                                                                                                                                                                    |
| --: | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | SIG Multi-cluster focuses on solving problems related to using several clusters together, addressing challenges in management and application building.                       |
|   2 | Multi-cluster adoption is driven by environment isolation, multi-tenancy, multi-cloud redundancy, data locality, capacity, and performance.                                   |
|   3 | Kubernetes was originally designed with the cluster as the universe, so the SIG adds APIs to allow clusters to know about themselves and other clusters.                      |
|   4 | The SIG aims to include diverse ecosystems by designing high-level APIs that remain consistent with other Kubernetes efforts and avoid solving optional problems.             |
|   5 | Key projects include Cluster Profile, About API, Work API, Placement Decision API, MCS API, and the Multi-cluster Runtime library.                                            |
|   6 | Cluster Profile allows external consumers to find cluster information and access credentials, while the About API helps clusters represent themselves.                        |
|   7 | The Work API distributes workloads to participating clusters, and the Placement Decision API allows schedulers to record placement decisions.                                 |
|   8 | The MCS API enables services to be published from one or more clusters to others, and the Multi-cluster Runtime allows writing reconciliation loops across multiple clusters. |
|   9 | Cluster Inventory credential plugins provide a modular way for hub clusters to request and look up spoke cluster credentials.                                                 |
|  10 | Two basic credential plugins, Secret Reader and ConfigMap Secret Reader, are provided and published as built artifacts at registry.k8s.io.                                    |
|  11 | Publishing software to registry.k8s.io requires using Prow and specific permissions, which presented initial challenges for the SIG.                                          |
|  12 | The Cluster Profile custom resource is now required to be namespace-scoped to establish important properties for consumers and producers.                                     |
|  13 | Namespace scoping helps manage duplicate cluster names and allows clients to watch specific subsets of clusters within a registry.                                            |
|  14 | The MCS API is nearing graduation, with V1 of the API tied to the KEP graduation process.                                                                                     |
|  15 | The MCS API allows services to be exported and imported across a cluster set, enabling high availability and transparent discovery.                                           |
|  16 | The MCS API has evolved since 2020, dropping Kube Proxy requirements, adding multi-cluster DNS, and supporting real-world requirements like optional endpoint sizes.          |
|  17 | A conformance suite is available to test MCS implementations against the specification requirements.                                                                          |
|  18 | Multi-cluster user research involves surveys and interviews to understand user pain points in deployment, maintenance, and troubleshooting.                                   |
|  19 | User insights indicate that configuration, target determination, and deployment triggering are often automated, while validation and recovery remain manual.                  |
|  20 | The maintenance journey involves complex loops of health checks and rollouts across multiple clusters, requiring significant human intervention.                              |
|  21 | Troubleshooting in multi-cluster environments is difficult due to configuration and networking differences, with current tools lacking cross-cluster visibility.              |
|  22 | Key challenges identified include manual intervention, fragmented tooling, lack of standardization, and increased operational complexity.                                     |
|  23 | The SIG encourages community involvement through user interviews, joining calls, contributing to conformance suites, and reviewing Cluster API Proposals.                     |
|  24 | There is no multi-cluster equivalent to Kube Cuddle yet, but efforts are underway to create a proxy or plugin for multi-cluster debugging.                                    |

# Video

[![Video thumbnail](https://img.youtube.com/vi/jgAAx20QyNY/hqdefault.jpg)](https://www.youtube.com/watch?v=jgAAx20QyNY)

[Watch on YouTube](https://www.youtube.com/watch?v=jgAAx20QyNY)
