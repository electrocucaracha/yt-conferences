---
layout: default
title: "etcd Operator, Rebuilt and Ready - Arka Saha, Broadcom"
nav_order: 293
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Ortho Shah from Broadcom presents an update on the Etcd operator project, detailing its evolution from the initial 0.1 release, which established basic cluster creation and scaling, to the 0.2 rele..."
resource: "https://www.youtube.com/watch?v=EXD3lipOa8A"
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

Ortho Shah from Broadcom presents an update on the Etcd operator project, detailing its evolution from the initial 0.1 release, which established basic cluster creation and scaling, to the 0.2 release that introduced TLS support for production readiness.
The presentation highlights a significant architectural shift in version 0.3, where the reliance on Kubernetes StatefulSets was replaced with a custom controller to better handle specific Etcd challenges, such as robustly recovering corrupted members without disrupting healthy nodes and managing Persistent Volume Claims more effectively.
This new controller design simplifies management by using a single controller to oversee the entire Etcd cluster lifecycle through two Custom Resource Definitions: the EtcdCluster and individual EtcdMember resources.
From a user experience perspective, the interface remains largely consistent with previous versions, utilizing YAML definitions for cluster configuration, but now includes a new feature to pause reconciliation, allowing users to manually resolve issues during upgrades without leaving the cluster in a stuck state.
Looking ahead, the team plans to implement alarm-driven reconciliation, repair mechanisms, and backup and restore capabilities in the upcoming 0.4 release, while inviting the community to contribute to the project.

# Main Points

|   # | Main point                                                                                                                                               |
| --: | -------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | The Etcd operator project has evolved from bootstrapping cluster creation in version 0.1 to adding TLS support in version 0.2 for production readiness.  |
|   2 | Version 0.3 replaced the fundamental StatefulSet controller with a custom controller to better manage Etcd clusters.                                     |
|   3 | StatefulSets face limitations in handling corrupted Etcd members because they only manage pod counts rather than Etcd membership.                        |
|   4 | Scaling down a StatefulSet to fix a corrupted member inadvertently removes healthy members, which is undesirable for cluster stability.                  |
|   5 | StatefulSet PVC templates can become stale when pods are removed, preventing the necessary refresh and attachment required for Etcd members.             |
|   6 | The new custom controller consolidates management into a single controller, eliminating the need for separate StatefulSet and Etcd cluster controllers.  |
|   7 | The architecture now utilizes two Custom Resource Definitions: the EtcdCluster for user definition and EtcdMember for managing individual pods and PVCs. |
|   8 | The custom controller enables robust recovery by identifying corrupted members, removing their pods and PVCs, and spinning up fresh resources.           |
|   9 | New members are added as learners and promoted to voters once they catch up, ensuring a smooth recovery process.                                         |
|  10 | User experience remains largely unchanged, with clusters still defined via YAML specifying version and size.                                             |
|  11 | A new feature allows users to pause reconciliation to manually fix stuck members during version upgrades before resuming normal operations.              |
|  12 | Upcoming features include alarm-driven reconciliation, repair capabilities, and backup and restore functionality in version 0.4.                         |
|  13 | The project encourages community contributions and further development of the Etcd operator ecosystem.                                                   |

# Video

[![Video thumbnail](https://img.youtube.com/vi/EXD3lipOa8A/hqdefault.jpg)](https://www.youtube.com/watch?v=EXD3lipOa8A)

[Watch on YouTube](https://www.youtube.com/watch?v=EXD3lipOa8A)
