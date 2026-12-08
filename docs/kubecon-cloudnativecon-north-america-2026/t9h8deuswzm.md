---
layout: default
title: "Cloud Native MySQL - Matt Lord"
nav_order: 278
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Matt Lord, a software engineer at PlanetScale and lead maintainer of the Vitess project, explains how Vitess enables cloud-native MySQL scaling by distributing data across hundreds or thousands of ..."
resource: "https://www.youtube.com/watch?v=t9H8DEuSwzM"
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

Matt Lord, a software engineer at PlanetScale and lead maintainer of the Vitess project, explains how Vitess enables cloud-native MySQL scaling by distributing data across hundreds or thousands of servers while maintaining full MySQL compatibility and appearing as a single server to users.
The solution addresses scaling challenges by providing features such as data sharding, resharding, materialized views, and automated operational tasks like backup, recovery, failure detection, and online schema changes, all designed to be invisible to end users and prevent service degradation.
Vitess is widely adopted by major companies like GitHub, Uber, Square, and Shopify, and it integrates natively with Kubernetes through an operator and the VTOrc orchestrator to ensure automated remediation and resiliency in cloud environments.
The presentation highlights that getting started is straightforward, involving the installation of the Kubernetes operator and following provided scripts to deploy a functional cluster, while also inviting the audience to attend project booths and maintainer talks for further engagement.

# Main Points

|   # | Main point                                                                                                                                             |
| --: | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
|   1 | Matt Lord, a software engineer at PlanetScale and lead maintainer of the Vitess project, presents how to run MySQL in a cloud-native way using Vitess. |
|   2 | The primary goal of Vitess is to help organizations scale their data layer when facing MySQL scaling challenges.                                       |
|   3 | Vitess enables scaling out from a single MySQL server or replica set to hundreds or thousands of MySQL servers.                                        |
|   4 | The system hides scaling complexity from users, making the distributed setup appear as a single MySQL server.                                          |
|   5 | Vitess provides management and operational features that allow scaling the data layer without proportionally scaling the management team.              |
|   6 | Key features include MySQL compatibility, vertical and horizontal sharding, and the ability to reshard data as hot shards emerge.                      |
|   7 | Users can build materialized views across the distributed dataset.                                                                                     |
|   8 | Operational capabilities include automated backup and recovery, automated failure detection, and online schema changes.                                |
|   9 | These operations are designed to be invisible to end users, preventing elevated latency or errors.                                                     |
|  10 | Vitess is indirectly used by major companies such as GitHub, Uber, Square, and Shopify.                                                                |
|  11 | In cloud-native environments, automation is essential to scale the data layer without increasing team size.                                            |
|  12 | Vitess runs natively in Kubernetes, positioning the data layer next to the application.                                                                |
|  13 | The VTOrc orchestrator provides MySQL-specific focus beyond standard pods and containers to ensure automatic failure detection and remediation.        |
|  14 | Resiliency is a key factor, allowing the system to degrade service gracefully rather than returning errors when nodes fail or are replaced.            |
|  15 | The system supports intelligent throttling and back pressure for internal operations like data migrations and resharding to avoid impacting users.     |
|  16 | Installing the Kubernetes operator is described as extremely easy, with examples available in the documentation and repository.                        |
|  17 | Users can clone the repository, create a namespace, and install the operator using the main branch or the latest release tag.                          |
|  18 | Scripts starting with 101 guide users through creating an initial cluster and performing various operations.                                           |
|  19 | Applying the YAML for the 101 script results in a fully functional Vitess cluster.                                                                     |
|  20 | Users can inspect logs for each component to understand interactions, communication, and created services.                                             |
|  21 | A project booth is available on Tuesday, Wednesday, and Thursday afternoons for questions about Vitess.                                                |
|  22 | A maintainer talk featuring Matt Lord and Florent is scheduled for 11:00 a.m. on Wednesday.                                                            |

# Video

[![Video thumbnail](https://img.youtube.com/vi/t9H8DEuSwzM/hqdefault.jpg)](https://www.youtube.com/watch?v=t9H8DEuSwzM)

[Watch on YouTube](https://www.youtube.com/watch?v=t9H8DEuSwzM)
