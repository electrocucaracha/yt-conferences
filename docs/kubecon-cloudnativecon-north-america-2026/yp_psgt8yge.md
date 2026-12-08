---
layout: default
title: "SIG Storage Intro and... Xing Yang, VMware by Broadcom, Hemant Kumar, Red Hat & Michelle Au, Google"
nav_order: 109
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "This session, led by Sig Storage co-chairs and tech leads from Broadcom, Red Hat, and Google, provides a comprehensive overview of recent Kubernetes storage enhancements and future directions."
resource: "https://www.youtube.com/watch?v=yP_PSgt8YgE"
youtube_stats:
  view_count: 0
  like_count: 1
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

This session, led by Sig Storage co-chairs and tech leads from Broadcom, Red Hat, and Google, provides a comprehensive overview of recent Kubernetes storage enhancements and future directions.
Key operational improvements include advanced volume health reporting that integrates with PVC and Pod objects, the ability to track when Persistent Volume Claims (PVCs) become unused to optimize costs, and improved cleanup of leftover files during Kubelet restarts.
Security features highlighted include the removal of the vulnerable in-tree Git repository volume plugin, the secure passing of Pod service account tokens via CSI secrets, and efficient SELinux relabeling at mount time.
Additionally, the presentation covers data protection advancements such as the GA release of Volume Group Snapshots for consistent multi-PVC backups, Change Block Tracking for efficient incremental backups, and the progression of the Container Object Storage Interface (COSI) toward beta.
Scheduling and ephemeral storage capabilities have also been expanded, featuring dynamic node-local ephemeral volumes, resizable memory-backed emptyDir volumes, and improved CSI driver-aware scheduling to prevent pods from landing on nodes without the necessary drivers.
Finally, the team outlined ongoing design efforts for modifying Persistent Volume topology, StatefulSet volume expansion, and enhanced CSI storage capacity tracking, inviting community participation in these active development areas.

# Main Points

|   # | Main point                                                                                                                                   |
| --: | -------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | Sig Storage owns Kubernetes storage API objects, in-tree volume plugins, CSI sidecars, and the Container Object Storage Interface (COSI).    |
|   2 | Volume health reporting allows CSI drivers to report controller and node health directly to PVC and Pod objects.                             |
|   3 | The external health monitor sidecar enables cross-vendor health monitoring by polling CSI drivers for PVC status.                            |
|   4 | Node-level health reporting allows drivers to report storage subsystem issues, such as unreachable NFS servers, to CSI Node objects.         |
|   5 | A new PVC condition tracks when a volume was last used, enabling users to identify unused volumes for cost savings.                          |
|   6 | Kubelet volume reconstruction improvements scan global mount paths to accurately clean up leftover files after node restarts.                |
|   7 | The in-tree Git repository volume plugin was disabled in 1.36 and will be removed in 1.39 due to security vulnerabilities.                   |
|   8 | Pod service account tokens are now passed through the CSI secrets field to prevent token leakage in driver logs.                             |
|   9 | SELinux relabeling with mount options became GA in 1.37, allowing constant-time relabeling at mount time instead of recursive file scanning. |
|  10 | Dynamic node-local ephemeral volumes, an alpha feature in 1.38, allow adding or removing volumes from a pod without recreation.              |
|  11 | Memory-backed emptyDir volumes can be dynamically resized in 1.38 beta, remounting tmpfs without restarting the container.                   |
|  12 | User and group fields on ephemeral volumes, targeting beta in 1.38, allow setting file ownership to avoid root-owned files.                  |
|  13 | Permission bits on emptyDir volumes, targeting beta in 1.38, enable setting the sticky bit to prevent cross-container file deletion.         |
|  14 | Bind mount options such as noexec, nosuid, and nodev can be set on any volume type, including PVCs, for security hardening.                  |
|  15 | Volume group snapshots reached GA in 1.36, enabling consistent point-in-time snapshots across multiple PVCs.                                 |
|  16 | Change block tracking, beta in 1.36, allows backup vendors to retrieve only changed blocks for efficient backups.                            |
|  17 | COSI, alpha in 1.37, provides APIs to provision object buckets similar to persistent volumes, with beta planned for 1.38.                    |
|  18 | Snapshot topology, a new alpha feature in 1.38, ensures snapshots are restored to nodes in compatible zones or regions.                      |
|  19 | Prevent pod scheduling allows CSI drivers to block pod scheduling to nodes lacking the required driver installation.                         |
|  20 | Cluster autoscaler integration with CSI node-aware scheduling improves volume attach limit awareness during scaling decisions.               |
|  21 | Kubelet can now dynamically poll CSI drivers for updated volume attach limits and evict pods if resources are exhausted.                     |
|  22 | Moving control node info to the control plane improves scalability by removing the need for cloud provider credentials on every node.        |
|  23 | CSI storage capacity scheduling policies allow bin-packing or spreading strategies based on available node storage.                          |
|  24 | Modifying persistent volume node affinity and topology is under active design to support dynamic volume expansion.                           |
|  25 | StatefulSet volume expansion is in design to allow direct size modification without manually patching individual PVCs.                       |
|  26 | Enhancements to CSI storage capacity tracking include evaluating PVCs together, supporting multiple storage pools, and reserving capacity.   |

# Video

[![Video thumbnail](https://img.youtube.com/vi/yP_PSgt8YgE/hqdefault.jpg)](https://www.youtube.com/watch?v=yP_PSgt8YgE)

[Watch on YouTube](https://www.youtube.com/watch?v=yP_PSgt8YgE)
