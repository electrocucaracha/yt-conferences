---
layout: default
title: "Architecture Without Gatekeepers: Decoupling for Neutrality - Kate Obiidykhata, Percona"
nav_order: 320
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Kate, a General Manager at Percona and maintainer of Open Everest, explains how the project tripled its traction by evolving from a stagnant, vendor-locked product into a neutral, community-driven ..."
resource: "https://www.youtube.com/watch?v=-qTOqQrBe94"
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

Kate, a General Manager at Percona and maintainer of Open Everest, explains how the project tripled its traction by evolving from a stagnant, vendor-locked product into a neutral, community-driven CNCF sandbox project.
The transformation involved two key shifts: operationally, Percona donated the project to the Cloud Native Computing Foundation to establish proper governance and protect its open-source legacy, and architecturally, the team refactored the core to be minimal, allowing new technologies and features to be added via lightweight providers and plugins.
This modular approach significantly lowered the barrier to contribution, enabling the community to add seven new technologies in just seven months and attract 89 new contributors with merged pull requests.
Kate concludes by emphasizing that neutrality, easy contribution pathways, and robust governance are essential for creating a welcoming environment that drives sustainable open-source growth.

# Main Points

|   # | Main point                                                                                                                    |
| --: | ----------------------------------------------------------------------------------------------------------------------------- |
|   1 | Kate is a general manager for Cloud Native at Percona and a maintainer of Open Everest.                                       |
|   2 | Open Everest is a CNCF project that allows users to run and manage databases, storage, and inference workloads in Kubernetes. |
|   3 | The project was originally created under the Percona brand to address pain points in running databases on Kubernetes.         |
|   4 | Initial development focused on MySQL, PostgreSQL, and MongoDB using open source Kubernetes operators.                         |
|   5 | Observability features were added using the open source Percona Monitoring and Management project.                            |
|   6 | The project initially suffered from low community traction because core elements were embedded and hard to contribute to.     |
|   7 | Percona renamed the project to Open Everest and donated it to the CNCF as a sandbox project.                                  |
|   8 | Donating the project provided proper governance that protects the open source legacy and prevents unauthorized changes.       |
|   9 | The move to CNCF resulted in immediate positive feedback and a significant increase in project stars.                         |
|  10 | An architectural shift made the core smaller and turned other components into plug-ins.                                       |
|  11 | Contributors no longer need to learn core Kubernetes primitives to add new features.                                          |
|  12 | Providers are small code pieces that reconcile custom resources and allow adding new technologies quickly.                    |
|  13 | Plugins are lightweight extensions that enable UI customization, AI co-pilot integration, and data exploration.               |
|  14 | Within three months of the architectural shift, the community added technologies like ClickHouse and KServe.                  |
|  15 | The number of supported technologies increased from three to twelve, with seven added in seven months.                        |
|  16 | The project gained 89 new contributors with merged pull requests, creating a high volume of review requests.                  |
|  17 | Neutrality is essential for the future of open source projects to create a welcoming environment.                             |
|  18 | Successful open source projects require easy code contribution paths and proper governance rules.                             |
|  19 | Percona invites the audience to join them at the Projects Pavilion for further discussion on data in Kubernetes.              |

# Video

[![Video thumbnail](https://img.youtube.com/vi/-qTOqQrBe94/hqdefault.jpg)](https://www.youtube.com/watch?v=-qTOqQrBe94)

[Watch on YouTube](https://www.youtube.com/watch?v=-qTOqQrBe94)
