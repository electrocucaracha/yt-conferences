---
layout: default
title: "Longhorn: Intro, Deep Dive and Q&A - Shuo Wu & David Ko, SUSE"
nav_order: 38
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "David Ko, an Engineering Director at SUSE, presented a comprehensive update on Longhorn, a cloud-native distributed block storage system for Kubernetes that is currently a CNCF incubating project."
resource: "https://www.youtube.com/watch?v=E0HO1-BdwWw"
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

David Ko, an Engineering Director at SUSE, presented a comprehensive update on Longhorn, a cloud-native distributed block storage system for Kubernetes that is currently a CNCF incubating project.
He detailed the system’s architecture, which consists of a control plane managed by the Longhorn Manager and a data plane featuring two distinct engines: the V1 engine based on iSCSI and sparse files, and the newer V2 engine leveraging SPDK for enhanced I/O performance through user-space processing and NVMe over Fabrics.
The presentation highlighted Longhorn’s steady community growth, with over 276,000 installed nodes and 60,000 clusters, alongside a significant increase in external contributions that the team is actively managing to support the project’s goal of CNCF graduation.
Key recent developments include the General Availability of the V2 data engine in version 1.12, the introduction of live upgrade capabilities for V2 volumes in version 1.13, and a four-month release cadence that ensures regular updates and patch support.
Looking ahead, the roadmap for version 1.14 focuses on implementing RDMA support for higher throughput, application-consistent snapshots, and shared block volumes, while benchmarking results demonstrate that the V2 engine significantly outperforms V1 in IOPS and throughput, particularly when dedicated CPU resources are allocated to SPDK.

# Main Points

|   # | Main point                                                                                                                                              |
| --: | ------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | Longhorn is a cloud-native distributed block storage system for Kubernetes, offering high availability, snapshots, and cross-cluster disaster recovery. |
|   2 | The project aims to be platform-agnostic, running on on-prem, cloud, and immutable infrastructure like MicroK8s, with a goal of CNCF graduation.        |
|   3 | Longhorn follows a four-month release cadence with minor releases in January, May, and September, supported by two months of patch support.             |
|   4 | Version 1.13 focuses on ensuring live upgrade capabilities for V2 volumes, requiring a specific upgrade path from 1.12.2 to 1.13.1.                     |
|   5 | Community adoption has grown by 21% in the past six months, with 276,000 nodes and 60,000 clusters installed globally.                                  |
|   6 | External contributions have increased significantly, with 80 pull requests from 50 unique contributors, aided by AI-assisted review processes.          |
|   7 | Design pillars include reliability, usability for day-one and day-two operations, and maintainability for quick issue identification.                   |
|   8 | The control plane uses a CSI driver and Longhorn Manager to handle volume lifecycle, scheduling, and IO control.                                        |
|   9 | V1 data engine uses iSCSI and sparse files, crossing user and kernel space, suitable for general-purpose IO performance.                                |
|  10 | V2 data engine leverages SPDK for user-space IO handling, improving performance through polling mode and NVMe over Fabrics.                             |
|  11 | V2 supports interruption mode, allowing resource sharing with workloads rather than requiring dedicated CPU cores for SPDK.                             |
|  12 | Data protection relies on copy-on-write snapshots for incremental backups and active-standby disaster recovery across clusters.                         |
|  13 | V1 live upgrades are concurrent across nodes, while V2 upgrades are node-by-node using target movement to maintain IO continuity.                       |
|  14 | Read-write many volumes are supported via NFS for file systems and migratable volumes for virtual machine workloads.                                    |
|  15 | Version 1.12 introduced V2 GA, fast cloning for space efficiency, and experimental storage tiering.                                                     |
|  16 | Version 1.13 enables V2 live upgrades and interruption mode, while 1.14 plans RDMA support and QoS improvements.                                        |
|  17 | Future features include shared block volumes, three-local replication for V2, dynamic CPU resizing, and IPv6 dual-stack support.                        |
|  18 | AI integration includes a customized EC BDF based on SPDK and fast cloning to optimize storage space for VM workloads.                                  |
|  19 | Performance benchmarks show V2 significantly outperforms V1 in IOPS and throughput, especially with dedicated CPU resources.                            |
|  20 | RDMA support for V2 is in development, with initial tests showing substantial performance gains over TCP-based connections.                             |

# Video

[![Video thumbnail](https://img.youtube.com/vi/E0HO1-BdwWw/hqdefault.jpg)](https://www.youtube.com/watch?v=E0HO1-BdwWw)

[Watch on YouTube](https://www.youtube.com/watch?v=E0HO1-BdwWw)
