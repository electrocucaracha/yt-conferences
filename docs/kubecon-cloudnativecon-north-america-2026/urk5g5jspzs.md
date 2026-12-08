---
layout: default
title: "etcd from 3.7 to 3.8 and Beyond - Siyuan Z, Marek S, Ivan V Castillo, Nont T W & Jeffrey Y"
nav_order: 359
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "This SIG-D maintainer track talk at KubeCon provides an update on the etcd project, highlighting recent leadership changes with Josh Berkus joining as co-chair and celebrating outstanding contribut..."
resource: "https://www.youtube.com/watch?v=urK5g5jspZs"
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

This SIG-D maintainer track talk at KubeCon provides an update on the etcd project, highlighting recent leadership changes with Josh Berkus joining as co-chair and celebrating outstanding contributors Nant and Jeffrey.
The presentation details the release of etcd 3.7, which focuses on modernization by retiring the Google Protobuf library and the v2 store, while introducing the headline feature "range stream" to mitigate memory spikes and improve throughput for large data requests.
Looking ahead to etcd 3.8, the team is pursuing ambitious performance goals, including implementing non-blocking defragmentation to enhance reliability, rewriting indexing structures for better pagination, and planning to introduce data compression to handle growing object sizes.
Additionally, the talk covers significant progress in the etcd operator, which has transitioned from a StatefulSet-based approach to a custom operator to enable safer recovery from partial and full cluster failures, with version 0.3.0 recently released.
The session concludes with a call for community contributions to support the accelerating release cadence and upcoming features, while addressing questions regarding the operator's production readiness and the strategic differences between etcd-level and Kubernetes-level compression.

# Main Points

|   # | Main point                                                                                                                                                    |
| --: | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | Josh Berkus joined the SIG-D team as a co-chair, replacing James Blair.                                                                                       |
|   2 | The current SIG-D leadership includes co-chairs Siyuan, Marek Chalupa, and Josh, with tech leads Marek, Fuwei, and Benjamin.                                  |
|   3 | Etcd 3.5 is supported until July 2026, while 3.6 and 3.7 are the latest active versions with ongoing patch releases.                                          |
|   4 | The project aims to maintain support for at least the latest three minor versions.                                                                            |
|   5 | Contributors Nant and Jeffrey were recognized for their work on the operator rewrite, robustness testing, and the range stream feature.                       |
|   6 | Etcd 3.7 focuses on modernization by replacing the deprecated Google Protobuf library with the Go Protobuf library.                                           |
|   7 | Version 3.7 retired the v2 store and cleaned up gRPC experimental flags to simplify upgrades and improve security.                                            |
|   8 | The range stream feature in 3.7 splits large range requests into adaptive byte-sized chunks to prevent memory spikes and out-of-memory errors.                |
|   9 | Range stream allows concurrent decoding of chunks, resulting in a two to three times throughput improvement for Kubernetes watch cache initialization.        |
|  10 | Both range stream and concurrent watch object decode are enabled by default in etcd 3.7 and Kubernetes 1.37.                                                  |
|  11 | Etcd 3.8 introduces an official scalability suite to validate performance under large data sizes and maintain consistent performance.                         |
|  12 | Non-blocking defragmentation has landed in 3.8, allowing background maintenance without locking the database or causing downtime.                             |
|  13 | The etcd 3.8 development includes a rewrite of indexing data structures to improve pagination and count request performance.                                  |
|  14 | Compression is planned for etcd 3.8 to handle growing object sizes, with algorithms like Snappy under consideration.                                          |
|  15 | The etcd operator moved from a StatefulSet-based design to a custom operator in version 0.3.0 to enable safe recovery from partial and full cluster failures. |
|  16 | Version 0.3.0 of the operator supports certificate management, patch upgrades, and comprehensive failure testing using go fail.                               |
|  17 | Future operator versions plan to add cluster access, authentication, backup, and restore capabilities.                                                        |
|  18 | The community meeting schedule is rotating every two weeks to accommodate contributors in the Asia-Pacific region.                                            |
|  19 | The etcd operator is currently in alpha status, with production readiness expected in approximately one year.                                                 |
|  20 | Compression in etcd offers better recovery options than client-side compression, as it allows for hash comparison and member repair in case of corruption.    |
|  21 | The project encourages new contributors to join areas such as etcd core, operator development, and documentation.                                             |

# Video

[![Video thumbnail](https://img.youtube.com/vi/urK5g5jspZs/hqdefault.jpg)](https://www.youtube.com/watch?v=urK5g5jspZs)

[Watch on YouTube](https://www.youtube.com/watch?v=urK5g5jspZs)
