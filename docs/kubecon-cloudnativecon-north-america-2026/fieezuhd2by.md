---
layout: default
title: "What Changes When Crossplane Adoption Gets Real - Mitchell Davis, American Family Insurance"
nav_order: 363
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Mitch Davis, who leads the cloud architecture team at American Family Insurance, explains how his team transformed infrastructure provisioning from a process taking days or weeks into one that deli..."
resource: "https://www.youtube.com/watch?v=FIeEZUhd2bY"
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

Mitch Davis, who leads the cloud architecture team at American Family Insurance, explains how his team transformed infrastructure provisioning from a process taking days or weeks into one that delivers results in minutes for over 50 teams.
By building on the Crossplane platform, the team moved away from fragmented, team-owned Terraform forks toward a centralized, self-service model that prioritizes developer ease of use.
Key to this adoption was redesigning the API using XRDs and compositions to hide complexity behind simple contracts, establishing sensible defaults with limited "escape hatches" for specific needs, and treating the platform as a product that requires close collaboration with developers.
The team also implemented a rigorous shipping strategy that rolls out changes by control plane tier, ensuring stability and trust, which allowed them to manage over 160 Kubernetes clusters across AWS and GCP.
Davis advises other platform drivers to design the API before the composition, listen to developer feedback to provide bounded choices, and earn trust through careful, tiered rollouts.

# Main Points

|   # | Main point                                                                                                                                                                 |
| --: | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | Mitch Davis leads the cloud architecture team for the Crossplane platform at American Family Insurance.                                                                    |
|   2 | Over 50 teams now use the platform to provision infrastructure in minutes, a process that previously took days or weeks.                                                   |
|   3 | Infrastructure management evolved from a central ticket-based model to decentralized Terraform forks, and finally to a centralized self-service model.                     |
|   4 | The initial Crossplane implementation focused on EKS but failed to gain user adoption because the API was designed by infrastructure engineers rather than for developers. |
|   5 | The team restructured the architecture using XRDs as the developer-facing contract and compositions to manage underlying complexity.                                       |
|   6 | The API design philosophy treats every visible field as a developer choice and every hidden field as a platform-owned default.                                             |
|   7 | Developer adoption required shifting the relationship from technical prescription to product-like service with sensible defaults and escape hatches.                       |
|   8 | Teams demanded a clear shared responsibility model defining what the platform owns versus what developers own.                                                             |
|   9 | Defaults were refined through direct conversations with developers to establish a middle ground between control and flexibility.                                           |
|  10 | An example of this approach is node disruption scheduling, where the default is nightly but teams can select specific presets like weekends.                               |
|  11 | This strategy is described as the "illusion of choice," providing self-service while keeping critical decisions pre-made by the platform.                                  |
|  12 | Shipping changes requires treating every update as a modification to live infrastructure, necessitating a controlled rollout process.                                      |
|  13 | The team successfully swapped the ingress controller across 30 EKS clusters with a single composition change without user disruption.                                      |
|  14 | All changes now roll out sequentially by control plane tier, starting with sandbox and pre-production before reaching production.                                          |
|  15 | The EKS success pattern was replicated to support 13 infrastructure patterns across both AWS and GCP.                                                                      |
|  16 | The platform currently manages over 160 Kubernetes clusters across two clouds for more than 50 teams.                                                                      |
|  17 | Key advice for driving adoption includes designing the API before the composition and listening to developer feedback.                                                     |
|  18 | Teams should be given bounded choices rather than unlimited options to maintain stability and ease of use.                                                                 |
|  19 | Trust is earned by rolling out changes one control plane tier at a time to manage risk effectively.                                                                        |

# Video

[![Video thumbnail](https://img.youtube.com/vi/FIeEZUhd2bY/hqdefault.jpg)](https://www.youtube.com/watch?v=FIeEZUhd2bY)

[Watch on YouTube](https://www.youtube.com/watch?v=FIeEZUhd2bY)
