---
layout: default
title: "SIG Scheduling Update: Multi-Level and... Heba Elayoty, Microsoft & Dominik Marcinski, Google"
nav_order: 105
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "The SIG Scheduling team announced a strategic shift from pod-based to workload-based scheduling, introducing new leadership and establishing a dedicated working group to manage the expanding scope ..."
resource: "https://www.youtube.com/watch?v=X-sfzoT-Kqw"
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

The SIG Scheduling team announced a strategic shift from pod-based to workload-based scheduling, introducing new leadership and establishing a dedicated working group to manage the expanding scope of collaboration across Kubernetes SIGs.
To structure this effort, the team defined distinct work streams for integrating Dynamic Resource Allocation (DRA), Workload Aware Scheduling (WAS), and autoscaling, aiming to eliminate duplicated logic and ensure consistent decision-making regarding placement, eviction, and resource sharing.
In the 1.38 release cycle, key achievements included the delivery of core WAS features such as gang scheduling, workload preemption, and topology-aware scheduling, alongside DRA enhancements like partitionable devices and in-place pod resize preemption.
The presentation detailed the technical implementation of these features, explaining how the scheduling framework uses consistent cluster state snapshots and plugin-based logic to handle complex scenarios like composite pod groups and multi-level topology options.
Finally, the team outlined a "North Star" integration model where the scheduler acts as the central decision engine, utilizing a read-only schedule library to support external controllers like the queue and autoscaler, thereby ensuring that each component focuses solely on its specific responsibilities within the workload lifecycle.

# Main Points

|   # | Main point                                                                                                                                                                                         |
| --: | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | SIG Scheduling is transitioning from pod-based to workload-based scheduling, requiring collaboration across multiple Kubernetes Special Interest Groups.                                           |
|   2 | New leadership has been added to the SIG, including Heba as SIG Chair and Matt as SIG TL, alongside a growth in active reviewers and approvers.                                                    |
|   3 | The SIG has established distinct work streams for DRA integration, Workload Aware Scheduling (WAS), auto-scaling, and core scheduler alignment to prevent duplicated effort.                       |
|   4 | Workload Aware Scheduling is integrated into the scheduler because it requires binding groups of pods simultaneously and accessing live node and DRA state for optimal placement decisions.        |
|   5 | DRA integration addresses three key problems: per-pod claims, shared claims for pod groups via a new capability, and optimizing shared device usage across pods without gang scheduling.           |
|   6 | In the 1.38 release cycle, core WAS features delivered include gang scheduling, workload preemption, label-based topology scheduling, and composite pod groups.                                    |
|   7 | Building block APIs were introduced to allow controllers like Job and Deployment to integrate more easily with workload-aware scheduling.                                                          |
|   8 | Non-WAS DRA features graduated to GA include partitionable devices, consumable capacity, and binding conditions.                                                                                   |
|   9 | The scheduling queue was improved by filtering unnecessary queuing hints to enhance performance.                                                                                                   |
|  10 | In-place pod resize preemption allows a pod to preempt other workloads when scaling up, a capability that was previously unavailable.                                                              |
|  11 | DRA node allocatable enables devices to claim native resources like CPU and memory during scheduling.                                                                                              |
|  12 | DRA preemption allows the scheduler to preempt pods using resource claims to schedule higher-priority workloads.                                                                                   |
|  13 | The scheduling framework maintains a consistent cluster state snapshot during the cycle, with plugins implementing specific logic for resource fit, affinity, and DRA.                             |
|  14 | Pod group scheduling uses a single snapshot for the entire workload, allowing plugins to produce pod group cycle state to determine if the group is schedulable based on minimum pod requirements. |
|  15 | Composite pod groups allow for hierarchical scheduling where a group of pod groups is evaluated, with reversion of assumed pods if the composite group fails its scheduling constraints.           |
|  16 | Topology-aware scheduling extends the framework to generate and iterate over topology options, using simulated snapshots to score and select the best placement option.                            |
|  17 | Building block APIs define four key fields for integration: scheduling policy, scheduling constraints, disruption mode, and device information.                                                    |
|  18 | A schedule library was created to provide read-only access to the scheduler logic, enabling integration with external controllers like the queue and auto-scaler.                                  |
|  19 | The goal for auto-scaler integration is to delegate provisioning to the auto-scaler while the scheduler handles binding and the schedule library handles what-if analysis.                         |
|  20 | The queue project is migrating common scheduling logic to the schedule library to ensure it functions as a pure queue rather than a queue with embedded scheduling logic.                          |
|  21 | Recent queue project updates include promoting features from alpha to beta, adding configurable preemptions, and implementing dynamic quota orchestration.                                         |

# Video

[![Video thumbnail](https://img.youtube.com/vi/X-sfzoT-Kqw/hqdefault.jpg)](https://www.youtube.com/watch?v=X-sfzoT-Kqw)

[Watch on YouTube](https://www.youtube.com/watch?v=X-sfzoT-Kqw)
