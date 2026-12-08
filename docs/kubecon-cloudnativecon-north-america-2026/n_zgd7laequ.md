---
layout: default
title: "From Packets to Paychecks: eBPF-Based Network Cost... Aanchal Khandelwal & Brian Ugie, Adobe"
nav_order: 329
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "At KubeCon, Brian and Anchal from Adobe’s internal platform team presented their solution for attributing network costs in multi-tenant Kubernetes clusters, addressing the challenge of connecting c..."
resource: "https://www.youtube.com/watch?v=n_Zgd7lAeqU"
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

At KubeCon, Brian and Anchal from Adobe’s internal platform team presented their solution for attributing network costs in multi-tenant Kubernetes clusters, addressing the challenge of connecting cloud bills to specific teams.
They developed a pipeline using Retina for eBPF-based traffic collection, Prometheus for metric storage, and a custom classification engine that maps network flows to AWS billing categories based on route tables and subnets.
To handle the high cardinality of flow data at scale, they implemented Prometheus sharding and recording rules to precompute metrics, ensuring the system could process data within a strict 15-minute window.
The pipeline outputs classified byte counts to S3, which a separate billing team uses to calculate proportional costs per namespace, ensuring allocations are accurate, explainable, and trusted by the teams.
Key lessons included the necessity of measuring bytes rather than flow counts, the importance of aligning internal categories with cloud provider billing logic, and the operational complexity of managing high-cardinality metrics across hundreds of clusters.

# Main Points

|   # | Main point                                                                                                                                            |
| --: | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | Adobe's internal platform team developed a pipeline to attribute network costs to specific teams in multi-tenant Kubernetes clusters.                 |
|   2 | The core problem is that cloud bills show total network spend but do not indicate which tenants or namespaces generated the traffic.                  |
|   3 | Accurate chargeback requires attribution that is precise, explainable, and consistent, rather than simply splitting the total bill.                   |
|   4 | Visibility tools like Hubble provide flow counts but lack the byte-level data and bidirectional ownership needed for volume-based billing.            |
|   5 | The solution uses Retina, a Microsoft open-source tool, to capture traffic metrics via eBPF at the kernel level on every node.                        |
|   6 | Prometheus collects these metrics, using sharding to handle high cardinality data across large clusters.                                              |
|   7 | A recording rule in Prometheus precomputes and rolls up raw bytes, attaching region and availability zone information to reduce query load.           |
|   8 | A classification job runs every 15 minutes to categorize traffic based on network topology, such as subnets, route tables, and peering connections.   |
|   9 | Traffic is classified into categories like internet, peering, transit gateway, VPC endpoint, local, and cross-AZ to match AWS billing structures.     |
|  10 | The pipeline outputs classified bytes to S3, where a separate billing team converts them into dollar amounts using actual AWS bills.                  |
|  11 | Billing is calculated by dividing each category's cost across namespaces based on their share of bytes in that specific category.                     |
|  12 | The system operates across approximately 85 clusters with up to 25 Prometheus shards per cluster to manage memory and query performance.              |
|  13 | High cardinality from tracking every pod and destination creates significant memory pressure, requiring manual tuning of shard counts and resources.  |
|  14 | Spiky workloads can cause Prometheus shards to run out of memory or time out, potentially causing classification runs to overlap and fail.            |
|  15 | The team uses a hash-mod sharding strategy to distribute load, though this requires careful monitoring and adjustment per cluster.                    |
|  16 | Key lessons include the distinction between visibility and attribution, the need for byte counts over flow counts, and following cloud routing logic. |
|  17 | The goal is to provide teams with a trusted, explainable allocation of network costs rather than just dividing the bill arbitrarily.                  |
|  18 | The pipeline stops at providing classified bytes, leaving pricing and invoicing to the dedicated billing team.                                        |
|  19 | Real data shows that internet egress, transit gateway, and cross-AZ traffic account for the majority of network spend.                                |
|  20 | The system allows teams to trace costs back to specific bytes, categories, and routes, ensuring transparency in billing.                              |

# Video

[![Video thumbnail](https://img.youtube.com/vi/n_Zgd7lAeqU/hqdefault.jpg)](https://www.youtube.com/watch?v=n_Zgd7lAeqU)

[Watch on YouTube](https://www.youtube.com/watch?v=n_Zgd7lAeqU)
