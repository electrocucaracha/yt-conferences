---
layout: default
title: "Velero: Faster Backups, Consistent Snapshots, Incremental... Shubham Dilip Pampattiwar, Red Hat"
nav_order: 313
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Shubham, a maintainer of the Velero project, presents three key features and a major milestone for this open-source Kubernetes backup and restore tool."
resource: "https://www.youtube.com/watch?v=BtRGurkmCHg"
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

Shubham, a maintainer of the Velero project, presents three key features and a major milestone for this open-source Kubernetes backup and restore tool.
To address the common issue of slow backups caused by single-threaded execution, Velero now supports parallel backup execution, allowing multiple jobs to run simultaneously while ensuring safety by preventing concurrent backups of the same namespaces.
Additionally, the introduction of volume group snapshot support resolves data inconsistency in multi-volume applications by capturing all relevant volumes at the exact same instant, thereby preventing corruption during restoration.
Furthermore, a new block-level data mover leverages Kubernetes change block tracking to perform incremental backups, copying only changed data blocks rather than entire volumes, which significantly reduces storage waste and backup times.
Finally, Shubham highlights Velero’s acceptance into the CNCF Sandbox as a significant vendor-neutral milestone and encourages the community to contribute to its incubation by documenting their usage scenarios and participating in the project’s development.

# Main Points

|   # | Main point                                                                                                                                             |
| --: | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
|   1 | Velero is an open source backup and restore tool for Kubernetes that supports cluster resources, volume data, and disaster recovery.                   |
|   2 | The project is vendor neutral, CSI native, and has over 750 million image pulls, 10,000 GitHub stars, and 400 contributors.                            |
|   3 | Previous backup processes were slow, inconsistent, and wasteful due to single-threaded execution, sequential volume snapshots, and full volume copies. |
|   4 | Velero 1.18 introduced parallel backups via a server flag to resolve slow queue times while preventing conflicts in shared namespaces.                 |
|   5 | Volume group snapshot support was added to capture all application volumes at the same instant, ensuring backup consistency for multi-volume apps.     |
|   6 | Users can enable volume group snapshots by adding a specific label to the volumes they wish to group together.                                         |
|   7 | Velero 1.19 introduced a block-level data mover that uses Kubernetes change block tracking to back up only changed blocks.                             |
|   8 | This incremental backup feature reduces data transfer significantly, such as backing up only 5 GB of changes on a 500 GB volume.                       |
|   9 | The new data mover works with any CSI driver supporting change block tracking and has been tested with Ceph and vSphere.                               |
|  10 | Velero was accepted into the CNCF sandbox this year, marking a major milestone for the project.                                                        |
|  11 | The project is maintained by a vendor neutral group including Red Hat, Broadcom, and Microsoft.                                                        |
|  12 | The team is currently working towards CNCF incubation status.                                                                                          |
|  13 | CNCF incubation requires documented adapters, so users are encouraged to submit usage details via a QR code or pull request.                           |
|  14 | Contributors can participate by working on open issues, features, or mentorship projects in the Velero repository.                                     |
|  15 | The presenter invites attendees to visit the Velero kiosk in the Project Pavilion booth on Wednesday for further discussion.                           |

# Video

[![Video thumbnail](https://img.youtube.com/vi/BtRGurkmCHg/hqdefault.jpg)](https://www.youtube.com/watch?v=BtRGurkmCHg)

[Watch on YouTube](https://www.youtube.com/watch?v=BtRGurkmCHg)
