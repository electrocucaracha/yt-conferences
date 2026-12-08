---
layout: default
title: "GitOps Meltdown: How a Commit Triggered a Cascading Delete of 39... Deepak Goel, Nutanix Inc"
nav_order: 238
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Deepak, CTO of Cloud Native at Nutanix, presents a case study on a catastrophic incident where a GitOps automation system inadvertently deleted an entire production environment consisting of 39 clu..."
resource: "https://www.youtube.com/watch?v=ZcD4Q57mAY8"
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

Deepak, CTO of Cloud Native at Nutanix, presents a case study on a catastrophic incident where a GitOps automation system inadvertently deleted an entire production environment consisting of 39 clusters.
The root cause was an accidental commit that removed a top-level Flux customization object, triggering a cascading deletion because the system’s reconcilers faithfully executed the "desired state" without distinguishing between valid and invalid configurations.
This event exposed critical architectural couplings, such as the Git server and Flux controller running on the same management cluster, allowing the deletion process to remove the very tools needed for recovery.
The recovery effort was complicated by untested daily backups that were too stale to be useful, forcing the team to recover application data from the underlying storage system’s recycle bin.
Key lessons learned include the necessity of shrinking the blast radius by isolating configurations, implementing deletion policies like "orphan" to prevent cascading deletes, and rigorously testing backup and recovery procedures to ensure resilience against such automation-driven failures.

# Main Points

|   # | Main point                                                                                                                                                                                               |
| --: | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | GitOps automation ensures the system matches the desired state in Git, but it cannot distinguish between a good and a bad desired state.                                                                 |
|   2 | A single erroneous commit that removed a top-level Flux Kustomization object triggered a cascading deletion of 39 production clusters.                                                                   |
|   3 | The incident was caused by three critical couplings: the Git server ran on the management cluster, Flux configuration was stored in Git, and all Kustomizations were children of a single parent object. |
|   4 | An operator accidentally committed a deletion of the top-level Kustomization while making unrelated changes, marking the entire resource tree for deletion.                                              |
|   5 | Initial debugging efforts failed because objects appeared to exist in the cluster, but they were actually marked for deletion with timestamps that were not checked.                                     |
|   6 | Restoring the Flux controller inadvertently completed the deletion process, as the new instance resumed pruning and removed all remaining resources.                                                     |
|   7 | Cluster recovery was rapid because Cluster API definitions remained in Git, allowing the infrastructure to be recreated quickly.                                                                         |
|   8 | Application data recovery was difficult because daily Velero backups were stale and had never been tested for restoration.                                                                               |
|   9 | Data was ultimately recovered from the underlying storage system's recycle bin, which retained deleted volumes for a set period.                                                                         |
|  10 | Recovery required freezing reconciliation, fixing the Git repository to restore the correct desired state, and disabling pruning to prevent further deletions.                                           |
|  11 | Key lessons include shrinking the blast radius by isolating configurations per cluster rather than using a single parent Kustomization.                                                                  |
|  12 | Teams should make bulk deletion harder by using deletion policies like "orphan" to prevent cascading deletes of child resources.                                                                         |
|  13 | Operators must understand the full lifecycle of stateful data, including PVC, PV, and storage layer retention policies.                                                                                  |
|  14 | Observability tools like logging agents can be deleted during an incident, so redundant monitoring systems are necessary.                                                                                |
|  15 | Backups must be tested regularly to ensure they are usable, and backup frequency should be increased for sensitive data.                                                                                 |
|  16 | Automation is only as safe as the desired state, so systems must be designed to handle erroneous states and protect against accidental deletions.                                                        |
|  17 | Teams should conduct regular disaster recovery drills to verify that they can restore systems from catastrophic failures.                                                                                |

# Video

[![Video thumbnail](https://img.youtube.com/vi/ZcD4Q57mAY8/hqdefault.jpg)](https://www.youtube.com/watch?v=ZcD4Q57mAY8)

[Watch on YouTube](https://www.youtube.com/watch?v=ZcD4Q57mAY8)
