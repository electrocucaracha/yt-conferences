---
layout: default
title: "RBAC as a Platform Capability:... Sean Corcoran & Erin Walter, Sony Interactive Entertainment"
nav_order: 55
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Aaron Walter and Sean Corkran from PlayStation present a case study on evolving their Kubernetes RBAC management from a complex, cron-job-based system to a scalable, platform-driven capability."
resource: "https://www.youtube.com/watch?v=HSiElMCPZmA"
youtube_stats:
  view_count: 0
  like_count: 3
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

Aaron Walter and Sean Corkran from PlayStation present a case study on evolving their Kubernetes RBAC management from a complex, cron-job-based system to a scalable, platform-driven capability.
As their environment scaled, the legacy tool "Masel" became a bottleneck due to chained pull requests, manual orchestration, and long wait times for resource application.
To address this, they implemented a centralized Kubernetes controller pattern on a hub cluster that manages resources across multiple child clusters using the Cluster Profile API.
This new architecture separates namespace configuration and access permissions into distinct custom resources, allowing independent automation systems to manage them without coordinating through shared Git repositories.
The controller handles dependency resolution, retries, and status reporting, significantly reducing onboarding times from over 30 minutes to approximately 2 minutes.
Additionally, they established a safe migration strategy using label-based ownership handovers and dry-run capabilities to transition existing resources from the legacy cron job to the new controller, ensuring clear ownership and preventing conflicts.

# Main Points

|   # | Main point                                                                                                                                                                                                            |
| --: | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | The team evolved their RBAC management from a complex cron job-based system to a platform capability using Kubernetes controller patterns to improve scalability and reduce operational complexity.                   |
|   2 | The legacy system, named Masel, used cron jobs on every cluster to apply YAML configurations, creating bottlenecks through chained pull requests and manual orchestration of namespace and permission dependencies.   |
|   3 | Organizational changes introduced new sources of truth for identity and access management, requiring automations to submit pull requests and coordinate timing to prevent drift and ensure correct resource ordering. |
|   4 | The new architecture utilizes a centralized hub cluster running a single controller instance that manages resources across all downstream child clusters, eliminating the need for per-cluster cron jobs.             |
|   5 | The system leverages the Cluster Profile API to dynamically discover and connect to new clusters without requiring controller redeployment or manual configuration updates.                                           |
|   6 | Namespace configuration and access permissions were split into two distinct custom resources: a Namespace CR for infrastructure details and a Namespace Binding CR for role-based access control.                     |
|   7 | This separation allows infrastructure automation and identity management systems to manage their respective resources independently without coordinating changes through a shared Git repository.                     |
|   8 | The controller handles dependency resolution, retries failures, and reports progress through status conditions, removing the need for clients to orchestrate operation sequencing or wait for scheduled jobs.         |
|   9 | Performance metrics show significant improvements, reducing namespace onboarding time from a best-case 30 minutes to under 2 minutes by eliminating wait times for cron jobs and CI validation steps.                 |
|  10 | Migration from the legacy cron job to the controller is managed using ownership labels, where the controller prioritizes its ownership and removes legacy labels to prevent conflicts.                                |
|  11 | A dry-run mode is supported in the controller to verify generated manifests before application, providing a safe mechanism for testing and a natural rollback option if needed.                                       |
|  12 | Security controls restrict resource creation to trusted automation clients and use Kubernetes RBAC to limit which resources specific identities can apply to the hub cluster.                                         |
|  13 | Key takeaways include separating resources with different lifecycles, using controllers for dependency management, exposing status as part of the API, and defining clear ownership to avoid state conflicts.         |

# Video

[![Video thumbnail](https://img.youtube.com/vi/HSiElMCPZmA/hqdefault.jpg)](https://www.youtube.com/watch?v=HSiElMCPZmA)

[Watch on YouTube](https://www.youtube.com/watch?v=HSiElMCPZmA)
