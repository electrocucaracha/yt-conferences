---
layout: default
title: "Rook: Intro and Deep Dive with Ceph Storage - Parth Arora & Blaine Gardner, IBM"
nav_order: 364
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Rook is an open-source project that integrates the Ceph distributed storage system into Kubernetes, allowing users to manage storage within their own data centers or cloud environments while mainta..."
resource: "https://www.youtube.com/watch?v=My3Zx6IQtL0"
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

Rook is an open-source project that integrates the Ceph distributed storage system into Kubernetes, allowing users to manage storage within their own data centers or cloud environments while maintaining consistency and durability.
The presentation highlights recent advancements, including improved erasure coding performance for large block sizes, a new Ceph CSI operator for better flexibility, and enhanced OSD replacement workflows that support shared metadata devices.
Additionally, the team introduced an NVMe over Fabrics gateway to enable high-throughput access for SmartNICs and GPUs, as well as experimental support for two-node edge environments using DRBD for high availability.
A significant portion of the talk addressed a critical CVE in Ceph’s authentication protocol, explaining how Rook automates key rotation to mitigate risks and ensure security compliance.
The session concluded with a Q&A covering technical details on replication settings, backfill mechanisms, and the specific requirements for resolving the security vulnerability.

# Main Points

|   # | Main point                                                                                                                                                  |
| --: | ----------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | Rook brings Ceph storage into Kubernetes clusters, managing state, configuration, and upgrades via Storage Classes and PVCs.                                |
|   2 | The architecture consists of Rook as the management layer, CSI for volume provisioning and mounting, and Ceph as the data layer.                            |
|   3 | Ceph is chosen for its consistent durability, sharding across availability zones, and support for file, block, and object storage.                          |
|   4 | Rook Ceph can be installed on bare metal or cloud environments to overcome cloud limitations like PV limits and performance inconsistencies.                |
|   5 | External Ceph clusters can be connected to Kubernetes in multi-tenant environments using Rook's external mode.                                              |
|   6 | Erasure coding reduces storage overhead compared to replica three while maintaining durability, though it may impact small I/O performance.                 |
|   7 | Recent Ceph improvements include direct reads from OSDs to lower latency and fast EC optimizations for production use.                                      |
|   8 | Ceph CSI has transitioned to a new operator for better flexibility and management of complex features.                                                      |
|   9 | Client I/O rate limiting is available for multi-tenant environments using Cgroup V2s IO max enforcement via volume attributes.                              |
|  10 | Ceph Messenger v2 is now the default for authentication, requiring kernel 5.11 or higher for optimal security and performance.                              |
|  11 | OSD replacement workflows have been improved for efficiency, including the ability to replace individual OSDs sharing metadata devices.                     |
|  12 | An NVMe over Fabrics gateway experiment allows Ceph RBD block devices to be accessed outside Kubernetes, supporting SmartNICs and GPU direct memory access. |
|  13 | Experiments are underway for two-node edge environments using DRBD to provide a tie-breaker for Ceph monitor redundancy.                                    |
|  14 | Security processes include using LLMs to scan code for issues, alongside regression tests and static analysis.                                              |
|  15 | A CVE in Ceph's CephX authentication protocol allowed service ticket manipulation to escalate privileges to admin keys.                                     |
|  16 | The CVE is resolved by introducing AES-256 key types and requiring core daemons (monitors, managers, OSDs, MDSs) to validate new tickets.                   |
|  17 | Rook automatically rotates safe keys during updates from 1.19 to 1.21, while CSI and RBD mirror keys require kernel 7+ for rotation.                        |
|  18 | Users should apply an eight-line patch and update to Rook 1.21 to resolve the CVE, with health warnings indicating remaining AES keys.                      |
|  19 | Erasure coding pools can share OSDs with replica three pools if the device class is configured appropriately.                                               |
|  20 | Ceph's default min size is two, allowing writes to succeed with two replicas while the third is written in the background.                                  |

# Video

[![Video thumbnail](https://img.youtube.com/vi/My3Zx6IQtL0/hqdefault.jpg)](https://www.youtube.com/watch?v=My3Zx6IQtL0)

[Watch on YouTube](https://www.youtube.com/watch?v=My3Zx6IQtL0)
