---
layout: default
title: "Hub → Managed Cluster: How Long Did the Workload Take? Did It... Suvaansh Kumar, Guidewire Software"
nav_order: 361
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Suvansh Kumar, a software engineer at Guidewire Software and maintainer of Open Cluster Management (OCM), presents a method to enhance deployment confidence by measuring the latency and arrival sta..."
resource: "https://www.youtube.com/watch?v=l6DIDyzWK20"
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

Suvansh Kumar, a software engineer at Guidewire Software and maintainer of Open Cluster Management (OCM), presents a method to enhance deployment confidence by measuring the latency and arrival status of workloads moving from a hub cluster to managed clusters.
He explains that OCM, a CNCF incubating project, utilizes a hub-and-spoke architecture to simplify multi-cluster deployments, replacing complex CI/CD pipelines that previously deployed directly to multiple AWS regions.
To address the need for visibility into cross-region disaster recovery scenarios, Kumar proposes installing an admission webhook on the hub cluster to record a precise timestamp (T1) when a workload is applied.
This timestamp is matched against a corresponding timestamp (T2) emitted by the managed cluster’s agent upon observing the workload, a feature contributed by Guidewire in OCM v1.4.
By subtracting T1 from T2 in observability tools, teams can calculate exact latency, while the absence of T2 within a defined timeout period indicates that the workload failed to arrive, allowing engineers to isolate connectivity issues from application failures.

# Main Points

|   # | Main point                                                                                                                                                                          |
| --: | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | Suvansh Kumar is a software engineer at Guidewire Software and a maintainer of Open Cluster Management (OCM).                                                                       |
|   2 | OCM is a CNCF incubating project that provides a hub and spoke architecture for deploying workloads to multiple clusters from a central hub.                                        |
|   3 | Guidewire previously used CI/CD pipelines to deploy directly to managed clusters in different AWS regions, which required years to build trust and still faced occasional failures. |
|   4 | The goal is to maintain the same level of deployment confidence when adding a hub cluster hop via OCM.                                                                              |
|   5 | Guidewire uses OCM to ensure disaster recovery by placing hub and managed clusters in different AWS regions.                                                                        |
|   6 | The proposed solution involves installing an admission webhook on the hub cluster to record an exact timestamp (T1) when a workload is applied.                                     |
|   7 | The managed cluster agent records a second timestamp (T2) when it observes the workload, using the same keys: manifest work name, managed cluster name, and generation.             |
|   8 | This log emission feature for observing workloads is available in OCM v1.4 and was contributed by Guidewire Software.                                                               |
|   9 | Latency can be calculated by subtracting T1 from T2 to determine how long the workload took to travel from the hub to the managed cluster.                                          |
|  10 | Observability tools can match the unique set of keys between T1 and T2 to track specific workload generations and their travel time.                                                |
|  11 | If T2 is not received within a defined timeout period after T1, it indicates the workload never arrived at the managed cluster.                                                     |
|  12 | This method allows teams to diagnose connectivity issues or other failures if a workload does not arrive within the expected timeframe.                                             |
|  13 | Implementing this approach provides clear visibility into customer workloads moving between AWS regions.                                                                            |
|  14 | It enables Guidewire to confidently attribute failures to factors other than OCM or the connectivity between the hub and managed clusters.                                          |
|  15 | The speaker is available at the OCM booth at Project Pavilion and the Kubevela booth at kiosk P3A on Wednesday from 3:30 to 5:00 p.m.                                               |
|  16 | The speaker is also available at the Kubevela booth on Thursday from 12:25 to 2:00 p.m.                                                                                             |
|  17 | The speaker encourages attendees to connect with him on LinkedIn.                                                                                                                   |

# Video

[![Video thumbnail](https://img.youtube.com/vi/l6DIDyzWK20/hqdefault.jpg)](https://www.youtube.com/watch?v=l6DIDyzWK20)

[Watch on YouTube](https://www.youtube.com/watch?v=l6DIDyzWK20)
