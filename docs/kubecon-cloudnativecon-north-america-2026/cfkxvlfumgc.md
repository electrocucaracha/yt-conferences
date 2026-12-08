---
layout: default
title: "Atlantis: What's New in IaC Orchestration - PePe Amengual, Zetron"
nav_order: 309
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Pepe Mengual, a maintainer of the Atlantis project, introduces the tool as an early GitOps Terraform workflow automation solution that listens for VCS webhooks or API calls to execute plan and appl..."
resource: "https://www.youtube.com/watch?v=cFkXVLFuMGc"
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

Pepe Mengual, a maintainer of the Atlantis project, introduces the tool as an early GitOps Terraform workflow automation solution that listens for VCS webhooks or API calls to execute plan and apply commands via pull request comments.
He highlights recent enhancements, including first-class OpenTofu integration, an alpha drift detection API, S3 plan storage, and Redis cluster support, while noting that the project is a self-deployed single binary available via Helm charts or GCP modules.
To improve security and performance, the team has removed Terraform and OpenTofu binaries from the base images to reduce size and startup time, and has addressed multiple critical vulnerabilities, such as path traversal and symlink issues, through published security advisories.
As Atlantis moves toward version 1.0, the project is implementing an experimental flag system for new features, similar to CNCF incubation processes, and is developing durable storage and plugin infrastructure to enable horizontal scaling and high availability.
Mengual encourages community involvement through the CNCF Slack channel and by reviewing pending pull requests, particularly those related to the ongoing durable storage initiatives.

# Main Points

|   # | Main point                                                                                                                                                              |
| --: | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | Atlantis is a GitOps Terraform workflow automation tool that listens for VCS webhooks or API calls to trigger plans and applies via pull request comments.              |
|   2 | The tool masks and cleans plan output to prevent the exposure of secrets in pull request logs.                                                                          |
|   3 | Atlantis is distributed as a single Go binary that users must deploy themselves, with support for Helm charts, GCP Cloud Run modules, and Debian or Alpine base images. |
|   4 | The project is moving toward version 1.0 by merging community contributions and addressing pending pull requests.                                                       |
|   5 | New features include first-class OpenTofu integration, an alpha drift detection API, S3 plan storage, and Redis cluster support for locking.                            |
|   6 | Terraform and OpenTofu binaries have been removed from container images to reduce size, improve startup speed, and mitigate security scan findings.                     |
|   7 | Users can still download specific Terraform or OpenTofu versions defined in the configuration file at runtime.                                                          |
|   8 | Fifteen security advisories have been published, including fixes for critical path traversal, symlink injection, approval bypasses, and clone URL validation issues.    |
|   9 | The project is implementing an experimental flag system to manage new features, allowing for incubation, promotion, or removal based on stability.                      |
|  10 | Durable storage support is being developed to enable full high availability and horizontal scaling in Kubernetes environments.                                          |
|  11 | A plugin infrastructure is planned to allow the use of Postgres or other databases and storage backends for state management.                                           |
|  12 | Community involvement is encouraged through the CNCF Slack channel, OpenTofu Day events, and review of specific pull requests regarding durable storage.                |

# Video

[![Video thumbnail](https://img.youtube.com/vi/cFkXVLFuMGc/hqdefault.jpg)](https://www.youtube.com/watch?v=cFkXVLFuMGc)

[Watch on YouTube](https://www.youtube.com/watch?v=cFkXVLFuMGc)
