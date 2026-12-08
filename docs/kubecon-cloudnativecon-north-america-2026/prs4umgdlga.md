---
layout: default
title: "From Citadel to Contract: Migrating a Monolith with 500+ Services... Holly Mooneyham, Cisco Meraki"
nav_order: 80
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Holly McComishim, a Lead Site Reliability Engineer at Cisco Meraki, presents a case study on migrating a 20-year-old monolithic architecture with over 500 services to a cloud-native platform."
resource: "https://www.youtube.com/watch?v=pRS4uMGDlGA"
youtube_stats:
  view_count: 0
  like_count: 3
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

Holly McComishim, a Lead Site Reliability Engineer at Cisco Meraki, presents a case study on migrating a 20-year-old monolithic architecture with over 500 services to a cloud-native platform.
She emphasizes that successful re-platforming is as much a socio-technical challenge as a technical one, requiring a clear "platform contract" and a strategy of earning "breaking change budget" by providing value to developers before enforcing architectural changes.
The migration utilized a transition architecture featuring a custom WireGuard-based service mesh to create 200,000 tunnels bridging the legacy system and Kubernetes, alongside a topology-aware scheduler to manage workload placement safely.
McComishim advises against tackling the hardest components first, instead recommending starting with simpler services to build momentum and using AI tools to accelerate the migration process.
Finally, she stresses the importance of securing business support, managing resistant teams by making the alternative to migration more painful, and ensuring the complete decommissioning of the old platform to realize the full benefits of the transition.

# Main Points

|   # | Main point                                                                                                                                                                                 |
| --: | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
|   1 | The speaker, a lead SRE at Cisco Meraki, presented a case study on migrating a 20-year-old monolith with over 500 services to a cloud-native architecture.                                 |
|   2 | The platform manages tens of millions of networking devices, generating over 100 gigabits per second of traffic and petabytes of time-series data.                                         |
|   3 | The original architecture relied on horizontal sharding with physical, geo-distributed machine pairs to handle scaling and data gravity.                                                   |
|   4 | Re-platforming was framed as a socio-technical challenge, emphasizing that people engineering is as critical as technical implementation.                                                  |
|   5 | The team avoided the high-risk approach of re-platforming and adopting new tech simultaneously by first creating detached Kubernetes clusters for non-critical "outpost" services.         |
|   6 | A business case was built around scaling limits, cost reduction, and force multiplication to secure organizational support for the migration.                                              |
|   7 | The "Elastic Shard" project introduced a transition architecture that bolted Kubernetes namespaces onto existing shards using tunnels to maintain database proximity.                      |
|   8 | A "platform contract" was defined to establish clear ownership, expectations, and interfaces between platform teams and users.                                                             |
|   9 | The concept of "breaking change budget" was introduced, where value created for users earns the right to break legacy assumptions.                                                         |
|  10 | The team had to build a custom WireGuard-based service mesh because existing tools like Network Service Mesh were not mature enough for their specific Layer 3 and IPv4/IPv6 requirements. |
|  11 | Approximately 200,000 WireGuard tunnels are currently running in production to bridge the gap between the legacy monolith and Kubernetes.                                                  |
|  12 | A topology-aware scheduler was developed to manage workload placement across both platforms, allowing service-by-service migration based on latency and resource needs.                    |
|  13 | Migration strategy prioritized "boring" services first to identify issues before tackling complex "big rocks" like databases and high-throughput management tunnels.                       |
|  14 | AI tools have significantly reduced the effort required for service migration, shifting the bottleneck to socio-technical problems and integration testing.                                |
|  15 | The team emphasized the importance of decommissioning the old platform to avoid maintaining a half-finished transition architecture.                                                       |
|  16 | Resistance from teams was managed by setting an expiry date for the old platform and making the alternative of building a custom architecture more painful than adopting the new one.      |
|  17 | Databases were migrated using Cloud Native PG for Postgres, with active collaboration to ensure Kubernetes was a viable and sustainable solution.                                          |
|  18 | A standardized Helm chart was used to abstract Kubernetes complexity, allowing teams to enable features like mTLS and database tunnels as needed.                                          |
|  19 | The deployment system includes hooks to verify Helm chart updates and resource health, automating non-breaking upgrades while requiring explicit acceptance for major changes.             |
|  20 | The organization is now beginning the next transition from cloud-native architectures to agentic AI technologies.                                                                          |

# Video

[![Video thumbnail](https://img.youtube.com/vi/pRS4uMGDlGA/hqdefault.jpg)](https://www.youtube.com/watch?v=pRS4uMGDlGA)

[Watch on YouTube](https://www.youtube.com/watch?v=pRS4uMGDlGA)
