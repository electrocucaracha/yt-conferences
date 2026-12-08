---
layout: default
title: "Lightning Harbor Update - Orlin Vasilev, SAP"
nav_order: 303
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Orlin, the Harbor community manager, presented an update on Harbor, a CNCF graduated project and cloud-native registry, highlighting its role in CI/CD pipelines for vulnerability scanning, signing,..."
resource: "https://www.youtube.com/watch?v=8paLi2EAvAw"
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

Orlin, the Harbor community manager, presented an update on Harbor, a CNCF graduated project and cloud-native registry, highlighting its role in CI/CD pipelines for vulnerability scanning, signing, and proxy caching.
He announced the recent release of Harbor 2.16, which introduces official ARM64 support, a migration from Redis to Valkey, and an internal database upgrade from Postgres 15 to 18, alongside new UI features for custom project roles and advanced proxy settings.
Orlin emphasized the project’s significant growth, noting a 40% increase in new contributors and a near-doubling of pull requests compared to the previous year, while urging the community to be patient with review times and to keep PRs small.
He also welcomed two new maintainers, Prasanth and Chennu, and proposed making Harbor the common registry for all CNCF projects via registry.cncf.io, inviting community participation through voting and contributions.

# Main Points

|   # | Main point                                                                                                                                                                                             |
| --: | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
|   1 | Harbor is a CNCF graduated project and the cloud-native registry of choice for many deployments, licensed under Apache 2.                                                                              |
|   2 | Harbor functions as a central hub in CI/CD pipelines where images and OCI artifacts are pushed before distribution to Kubernetes clusters.                                                             |
|   3 | Key features include vulnerability scanning, signing, policies, and proxy caching for air-gapped environments or bypassing Docker Hub limits.                                                          |
|   4 | Harbor 2.15, the latest major release, introduced Cosign V3 bundles, replication adapters for JFrog and AWS ECR, and updated proxy caching connection limits.                                          |
|   5 | Harbor 2.16, released recently, officially supports ARM64 architecture thanks to contributions from the ARM support team.                                                                              |
|   6 | The 2.16 release migrated the internal cache from Redis to Valkey and improved UI usability by allowing custom project roles and advanced proxy caching settings.                                      |
|   7 | Upgrading to Harbor 2.16 requires migrating the internal database from Postgres 15 to 18, necessitating a database backup and re-enabling webhooks for private networks which are disabled by default. |
|   8 | Since the last KubeCon, the project has gained 141 new contributors, a 40% increase compared to the previous year, along with 410 new forks.                                                           |
|   9 | Pull request volume has nearly doubled, increasing from 562 last year to 1,213 this year, which has strained the small review team and requires community patience.                                    |
|  10 | The community is encouraged to keep pull requests small and to participate in reviewing PRs to alleviate the burden on maintainers.                                                                    |
|  11 | Two new maintainers, Prasanth and Chennu, have joined the team, with Prasanth having progressed from the mentorship program to a maintainer role.                                                      |
|  12 | A proposal has been launched to establish registry.cncf.io, designating Harbor as the common registry for all CNCF projects.                                                                           |
|  13 | Harbor users are invited to open pull requests to be added to the adapters file and to join community meetings via the provided QR code.                                                               |

# Video

[![Video thumbnail](https://img.youtube.com/vi/8paLi2EAvAw/hqdefault.jpg)](https://www.youtube.com/watch?v=8paLi2EAvAw)

[Watch on YouTube](https://www.youtube.com/watch?v=8paLi2EAvAw)
