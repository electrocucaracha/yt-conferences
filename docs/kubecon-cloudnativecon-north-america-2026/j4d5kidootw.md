---
layout: default
title: "After Admission: Kernel Enforcement for Agents Kyverno Let In - Sal Kimmich"
nav_order: 218
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: Saurabh Garg from Anaconda presents a strategy for optimizing AI/ML workload placement at scale by unifying Kueue and Kyverno to address the rising costs and complexity of modern compute infrastruc...
resource: "https://www.youtube.com/watch?v=j4D5kIDOotw"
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

Saurabh Garg from Anaconda presents a strategy for optimizing AI/ML workload placement at scale by unifying Kueue and Kyverno to address the rising costs and complexity of modern compute infrastructure.
The talk distinguishes between dispatch, which focuses on structural fitment and availability, and placement, which enforces business requirements such as data locality, time-of-day constraints, and budget allocations.
By leveraging Metaflow for workload submission, Kueue for encoding compute shapes and quotas, and Kyverno for policy-based admission control, the proposed architecture allows teams to define placement rules as code without requiring custom controller logic.
This approach ensures that workloads are admitted only when they match specific queue conditions, such as branch labels or time windows, thereby preventing costly misallocations and ensuring compliance.
Ultimately, this unified framework provides a versioned, auditable, and enforceable method for managing compute resources, allowing organizations to optimize for both cost efficiency and operational reliability while maintaining a clear audit trail for every placement decision.

# Main Points

|   # | Main point                                                                                                                                            |
| --: | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | The number of H100 equivalents sold increased threefold in 2024 and 2025, reaching 13.6 million units and 7.5 gigawatts of compute power.             |
|   2 | Projected compute power will rise to 25 gigawatts between 2026 and 2027, associated with 192 billion dollars in spend for 2025.                       |
|   3 | H100 rental prices increased by 45% year-on-year, rising from approximately 2 dollars to 2.29 dollars per hour.                                       |
|   4 | Dispatch focuses on structural fitment and availability, determining if a workload fits on a specific node based on CPU, GPU, or network attributes.  |
|   5 | Placement is driven by business requirements such as data locality, time-of-day constraints, budget allocations, and specialized network interfaces.  |
|   6 | Placement decisions involve attributes added on top of compute, such as reserved versus preemptible capacity and data proximity.                      |
|   7 | The unified architecture uses Metaflow to generate AI/ML workloads, Kverno to enforce business policies, and Kueue to manage quotas and capacity.     |
|   8 | Intent and enforcement are handled through versioned and auditable policies that do not require custom controller code.                               |
|   9 | Kueue encodes compute shapes, network substrates, and capacity quotas to admit workloads only where resources match requirements.                     |
|  10 | Kverno policies enforce business rules regarding workload displacement, OS architectures, instance types, and compliance at admission time.           |
|  11 | Metaflow is a Python library that allows data scientists to deploy AI/ML applications to Kubernetes without managing infrastructure details.          |
|  12 | Metaflow supports dependency management via Conda, UV, and PyPI, and uses Argo Workflows for production-grade orchestration.                          |
|  13 | Platform teams define policies as code using ConfigMaps to store node group properties such as data location and network interfaces.                  |
|  14 | Kverno validating policies encode Kueue conditions as CEL rules to validate job labels against queue conditions and node group properties.            |
|  15 | At submission time, Metaflow adds custom labels for project, branch, and time of day to the workload.                                                 |
|  16 | Kverno validates these labels at admission, denying the job if rules fail, while Kueue admits the workload if quota and time windows match.           |
|  17 | A concrete example shows a workload with a test branch being denied on a production queue but accepted on a test queue within a specific time window. |
|  18 | Kverno CEL policies match on API versions and job creation events, reading rules from ConfigMaps to validate branch and time constraints.             |
|  19 | The system avoids custom controllers by leveraging native support from Kueue, Kverno, and Metaflow for external variables and API calls.              |
|  20 | Every placement decision is auditable, tracing back to specific policies and queues without requiring controller releases.                            |
|  21 | Key takeaways include treating placement separately from dispatch, expressing intent as policy, and ensuring all decisions are auditable.             |

# Video

[![Video thumbnail](https://img.youtube.com/vi/j4D5kIDOotw/hqdefault.jpg)](https://www.youtube.com/watch?v=j4D5kIDOotw)

[Watch on YouTube](https://www.youtube.com/watch?v=j4D5kIDOotw)
