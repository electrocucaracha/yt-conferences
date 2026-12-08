---
layout: default
title: "Kubernetes Data Protection WG Intro & Deep Dive - Dave Smith-Uchida & Xing Yang, Broadcom"
nav_order: 75
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "The Kubernetes Data Protection Working Group, co-chaired by Xing Yang and Dave Smith Uchida, aims to address the gap in day-two operations by providing native building blocks for data protection, s..."
resource: "https://www.youtube.com/watch?v=nLu64NsII30"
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

The Kubernetes Data Protection Working Group, co-chaired by Xing Yang and Dave Smith Uchida, aims to address the gap in day-two operations by providing native building blocks for data protection, specifically focusing on backing up Kubernetes metadata and persistent volume data.
The session detailed key technical advancements, including the Container Object Storage Interface (COSI) for dynamic bucket provisioning, Change Block Tracking for efficient incremental backups, and Consistent Group Snapshots to ensure application consistency across multiple volumes.
Additionally, the group is developing new APIs for volume replication and snapshot topology to support multi-zone accessibility.
Dave Smith Uchida presented two white papers under construction: one on best practices for data protection and another on cyber recovery, which addresses adversarial threats like ransomware by emphasizing immutable backups, supply chain security, and alignment with regulatory frameworks such as NIST and the EU’s Digital Operational Resilience Act.
The working group invites contributions from system operators, developers, and storage vendors to help finalize these documents and advance the standardization of data protection in Kubernetes.

# Main Points

|   # | Main point                                                                                                                                                                                                |
| --: | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | The Kubernetes data protection working group was formed to address limited day-two operations, specifically data protection, by building Kubernetes-native building blocks.                               |
|   2 | Kubernetes day-one operations are well-supported via persistent volumes and workload APIs, but day-two operations like data protection remain limited.                                                    |
|   3 | GitOps recreates manifests but does not store secrets, config maps, or persistent volume data in Git, necessitating dedicated data protection solutions.                                                  |
|   4 | The backup workflow requires backing up both Kubernetes metadata and data stored in persistent volumes to a backup repository.                                                                            |
|   5 | Data in persistent volumes can be backed up using native data dumps or a controller-coordinated approach that quiesces the application before taking a snapshot.                                          |
|   6 | The restore workflow involves importing backups, restoring Kubernetes metadata, and rehydrating PVCs from volume snapshots or native data dumps.                                                          |
|   7 | Container Object Storage Interface (COSI) provides Kubernetes APIs to provision object buckets similarly to PVCs, with bucket classes, claims, and buckets mirroring storage classes, PVCs, and PVs.      |
|   8 | COSI is currently at v1 alpha 2 in Kubernetes 1.27, with plans to move to beta in 1.38, supporting multi-bucket access and different access modes for various data types.                                 |
|   9 | Snapshot topology features allow specifying accessibility requirements for snapshots, adding node affinity to pods, and validating that snapshots can be restored on selected nodes.                      |
|  10 | Change block tracking moved to beta in Kubernetes 1.36, enabling efficient incremental backups by identifying only changed blocks between snapshots.                                                      |
|  11 | Change block tracking introduces a new CSI snapshot metadata service and CRs to stream metadata to backup applications via gRPC, bypassing the API server.                                                |
|  12 | Consistent group snapshot moved to GA in Kubernetes 1.36, allowing simultaneous snapshots across multiple PVCs to ensure application consistency during restore.                                          |
|  13 | Volume replication is under discussion in the working group, requiring new Kubernetes APIs and CSI spec changes to manage replication between sites.                                                      |
|  14 | A white paper on best practices for data protection is nearing completion, covering application resiliency needs, strategy selection, and operator structuring.                                           |
|  15 | A second white paper on cyber recovery addresses ransomware threats, emphasizing that ransomware is adversarial and requires verifying backups and control planes.                                        |
|  16 | Ransomware threat vectors include erasing backups, locking down data, removing or poisoning snapshots, and using hidden network vectors for exfiltration.                                                 |
|  17 | Defenses against ransomware include using immutable backups in compliance mode, air-gapping backup storage, and securing credentials with dynamic security tokens via OIDC.                               |
|  18 | Recovery from ransomware requires software air-gapping, forensic investigation to find exfiltration pinholes, and using AI scanners to verify the cleanliness of restored environments.                   |
|  19 | Recommendations in the white papers are aligned with regulatory frameworks such as NIST storage infrastructure security guidelines, zero trust principles, and the EU Digital Operational Resilience Act. |
|  20 | The working group invites involvement from system operators, developers, and storage vendors, holding bi-weekly meetings and maintaining a mailing list and Slack channel.                                |
|  21 | Change block tracking implementation in Kubernetes leverages existing storage system capabilities, providing a neutral API format to return change block records efficiently.                             |
|  22 | COSI supports both dynamic provisioning of new buckets and static import of existing buckets from object storage providers like S3, Azure Blob, or GCS.                                                   |

# Video

[![Video thumbnail](https://img.youtube.com/vi/nLu64NsII30/hqdefault.jpg)](https://www.youtube.com/watch?v=nLu64NsII30)

[Watch on YouTube](https://www.youtube.com/watch?v=nLu64NsII30)
