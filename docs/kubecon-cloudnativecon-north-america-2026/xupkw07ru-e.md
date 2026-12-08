---
layout: default
title: "Why Quotas Are Hard in Kubernetes: Lessons from... Deepak Kinni & Xing Yang, VMware by Broadcom"
nav_order: 236
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "This presentation by Broadcom engineers Xingyang and Deepak explores the complexities of implementing resource quotas in Kubernetes, specifically focusing on storage."
resource: "https://www.youtube.com/watch?v=xupkw07ru-E"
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

This presentation by Broadcom engineers Xingyang and Deepak explores the complexities of implementing resource quotas in Kubernetes, specifically focusing on storage.
The speakers explain that while native Kubernetes resource quotas prevent noisy neighbors and runaway provisioning, they face significant challenges such as race conditions, CAP theorem trade-offs favoring consistency over availability, and the inability to track usage across multiple object kinds or shared namespaces.
To address these limitations for vSphere, the team developed a custom storage quota system featuring a quota webhook, extension services, and hierarchical controllers that allow for policy-level limits and shared quotas across namespaces.
Key design decisions include using fixed lock ordering to prevent deadlocks, failing closed to ensure safety, and implementing periodic synchronization to repair "phantom reservations" caused by unordered webhook executions.
The session concludes with a live demonstration of the system enforcing limits on PVCs and volume snapshots, followed by a discussion on potential future enhancements, such as open-sourcing the control plane and supporting volume expansion recovery.

# Main Points

|   # | Main point                                                                                                                                                                              |
| --: | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | Resource quotas in Kubernetes prevent noisy neighbors, runaway provisioning, and control plane pressure by enforcing per-namespace hard limits at creation time.                        |
|   2 | Standard resource quotas track compute, storage capacity, PVC counts, and object counts, using scopes to filter which objects are counted.                                              |
|   3 | The quota lifecycle involves an admission plugin intercepting requests, evaluating usage against limits, and updating status before persisting objects to etcd.                         |
|   4 | Design choices include optimistic locking via compare-and-swap, look-aside caches to avoid stale data, and per-namespace batching to reduce write conflicts.                            |
|   5 | Race conditions can occur during concurrent requests, causing retries to fail even when quota remains, a common challenge in distributed quota systems.                                 |
|   6 | Kubernetes resource quotas prioritize consistency and partition tolerance (CP) over availability, failing closed if quota evaluation is impossible.                                     |
|   7 | A custom storage quota system was built for vSphere to address limitations of standard quotas, including tracking usage across multiple object kinds and policies.                      |
|   8 | Key requirements for the custom system included tracking actual usage, specifying limits at namespace and policy levels, and handling nuances like variable snapshot sizes.             |
|   9 | The custom architecture comprises a quota webhook for reservations, an extension service for capacity queries, controllers for usage reporting, and a quota controller for aggregation. |
|  10 | The CRD model aggregates storage policy usage into storage policy quotas, which are then rolled up into storage quotas that can span multiple namespaces.                               |
|  11 | Webhooks are unordered, leading to phantom reservations if downstream webhooks reject requests after the quota webhook has reserved capacity.                                           |
|  12 | Deadlocks in shared quota hierarchies are prevented by enforcing a fixed lock order from child to parent.                                                                               |
|  13 | Partial failures are handled by writing parent quotas first, ensuring the system remains over-reserved rather than under-reserved to maintain safety.                                   |
|  14 | Phantom reservations are repaired by a periodic sync that only lowers reservation amounts and skips namespaces touched after the snapshot to avoid overwriting live data.               |
|  15 | The custom system favors consistency and partition tolerance, rejecting requests when components are unreachable to avoid serving incorrect quota data.                                 |
|  16 | Consistency is enforced through synchronous reservations on the hot path, while usage reporting is asynchronous, resulting in eventual consistency.                                     |
|  17 | A demo demonstrated assigning policies to namespaces, setting namespace and policy-level limits, and verifying that PVC creation updates quota usage.                                   |
|  18 | The demo showed that creating a PVC exceeding the policy limit results in rejection by the webhook, with no change to reserved or used quota.                                           |
|  19 | Volume snapshot quota usage is calculated based on actual data written, distinct from the full PVC capacity, and is aggregated into the total storage quota.                            |
|  20 | The custom quota system is currently internal but the CRDs are open source, with potential for upstream contribution if community interest exists.                                      |
|  21 | Quota limits are typically assigned by administrators to manage shared resources among teams, as application teams generally prefer unlimited access.                                   |
|  22 | Hierarchical quotas allow limits to be aggregated across multiple namespaces, providing a unified view for applications spanning different namespaces.                                  |
|  23 | The system currently does not support recovering quota from failed volume expansions, though this is identified as a necessary future improvement.                                      |
|  24 | GPU quotas are not supported by this storage-specific system, as the CRDs are designed exclusively for storage resources.                                                               |

# Video

[![Video thumbnail](https://img.youtube.com/vi/xupkw07ru-E/hqdefault.jpg)](https://www.youtube.com/watch?v=xupkw07ru-E)

[Watch on YouTube](https://www.youtube.com/watch?v=xupkw07ru-E)
