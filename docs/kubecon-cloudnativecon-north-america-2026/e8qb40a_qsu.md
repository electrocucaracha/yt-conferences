---
layout: default
title: "K3s Lightning Update - Orlin Vasilev, SAP"
nav_order: 292
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Oren, the K3s community manager, introduced K3s as a lightweight, single-binary Kubernetes distribution that is under 100 MB, boots in seconds, and allows for immediate deployment via a simple curl..."
resource: "https://www.youtube.com/watch?v=e8qb40A_qsU"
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

Oren, the K3s community manager, introduced K3s as a lightweight, single-binary Kubernetes distribution that is under 100 MB, boots in seconds, and allows for immediate deployment via a simple cURL command.
He highlighted the recent release of version 1.36.6, which includes critical fixes for systemd restart loops on slow networks and backports from version 1.37.2, while also noting that Gateway API CRDs are now included out of the box to simplify setup.
The team announced a migration of their container images from the Docker Hub Rancher organization to the GitHub Container Registry, advising users in air-gapped or private registry environments to review the official blog post for necessary configuration updates.
Additionally, Oren shared positive community growth metrics, including 1,600 new GitHub stars, 238 new forks, and 44 new contributors since the last KubeCon, demonstrating active engagement and project stability.
Finally, he encouraged the community to explore related tools like Kairos, K3D, and K3K, contribute their use cases to the project’s documentation, and visit the K3s booth at P82 for further discussions.

# Main Points

|   # | Main point                                                                                                                                                                                      |
| --: | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | K3S is a lightweight Kubernetes distribution featuring a single binary under 100 MB that boots in seconds and is battery included for immediate deployment.                                     |
|   2 | Installation can be performed via a simple cURL command, allowing users to start deploying workloads within under 10 seconds.                                                                   |
|   3 | The K3S 1.36.6 release was synchronized with Kubernetes 1.36.6 and includes component bumps and critical fixes.                                                                                 |
|   4 | A significant fix in version 1.36.6 addresses system D restart loops caused by slow networks, preventing crash loop backoff situations.                                                         |
|   5 | All fixes from version 1.37.2 have been backported to 1.36.6, allowing users to remain on the 1.36 series while receiving the latest updates.                                                   |
|   6 | Gateway API CRDs are now included out of the box in K3S, eliminating the need for manual installation and setup for HTTP routes and gateways.                                                   |
|   7 | K3S images are migrating from the Docker IO Rancher organization to the GitHub container registry due to platform limits and neutrality requirements.                                           |
|   8 | Users running default K3S do not need to take action for the registry migration, but those in air-gapped environments or using private registries like Harbor must update their configurations. |
|   9 | A blog post on the K3S site provides specific instructions for users who need to adjust their setups for the new image registry location.                                                       |
|  10 | Since the last KubeCon, the project has gained 1,600 GitHub stars and 238 forks, indicating active community engagement and project stability.                                                  |
|  11 | The K3S project has a total of 1,339 contributors, with 44 new contributors added since the last KubeCon event.                                                                                 |
|  12 | Community articles highlighting various K3S use cases are available for review to demonstrate real-world applications.                                                                          |
|  13 | K3S is integrated into several tools, including Kairos, K3D for running K3S in Docker, and K3K for running K3S within Kubernetes.                                                               |
|  14 | Contributors are encouraged to submit pull requests to the doctor file to share their stories and use cases with the community.                                                                 |
|  15 | The K3S team will be available at the Kiosk at P82 from 10:30 AM to 2:30 PM for further discussions and support.                                                                                |

# Video

[![Video thumbnail](https://img.youtube.com/vi/e8qb40A_qsU/hqdefault.jpg)](https://www.youtube.com/watch?v=e8qb40A_qsU)

[Watch on YouTube](https://www.youtube.com/watch?v=e8qb40A_qsU)
