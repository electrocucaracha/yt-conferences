---
layout: default
title: "Horizontally Scale MySQL on Kubernetes - Matt Lord & Florent Poinsard, PlanetScale"
nav_order: 129
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: This presentation by Matt Lord and Florian from Planet Scale introduces Vitess as a solution for horizontally scaling MySQL within Kubernetes environments.
resource: "https://www.youtube.com/watch?v=F4B6bckiio0"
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

This presentation by Matt Lord and Florian from Planet Scale introduces Vitess as a solution for horizontally scaling MySQL within Kubernetes environments.
The speakers explain that while vertical scaling eventually becomes cost-prohibitive and operationally difficult, Vitess distributes workloads across hundreds or thousands of MySQL servers while maintaining a single-server interface for applications and users.
Key concepts such as keyspaces, shards, and key ranges are defined to illustrate how data is partitioned and routed efficiently.
The talk highlights critical features including automated failover, online schema changes, and the ability to move data between keyspaces or reshard without downtime, ensuring that operational complexity does not impact end user experience.
A live demo demonstrates the resharding process, showing how traffic can be switched from a saturated shard to new shards with minimal latency impact and the option to revert if issues arise.
Finally, the presenters address advanced use cases like cross-cluster replication for disaster recovery and provide insights on managing network costs and data consistency during migrations.

# Main Points

|   # | Main point                                                                                                                                                                    |
| --: | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | Vitess enables horizontal scaling of MySQL workloads across hundreds or thousands of servers while presenting a single MySQL interface to applications.                       |
|   2 | Vertical scaling costs become exponential and cause operational strain, whereas Vitess distributes data and traffic to maintain performance without increasing instance size. |
|   3 | A keyspace is a logical abstraction of a database spread across shards, which are partitions of data defined by key ranges.                                                   |
|   4 | Sharding is configured using Vindexes in the VSchema to route specific rows to designated shards based on a chosen hashing method.                                            |
|   5 | The architecture includes stateless VTGates for query parsing and routing, VTTablets for managing MySQL instances, and a topology server for metadata and coordination.       |
|   6 | VTOrchestrator handles complex operations like resharding, while the Vitess Operator ensures Kubernetes state reconciliation and automatic failover.                          |
|   7 | Vitess is used by major companies like Slack, GitHub, and Uber, providing confidence in its reliability for high-scale environments.                                          |
|   8 | Data migration into Vitess uses unmanaged tablets and the Move Tables workflow to copy data and stream changes from a source database.                                        |
|   9 | The Move Tables workflow supports reversible traffic switching, allowing operators to revert to the source if latency or errors occur after migration.                        |
|  10 | Vertical sharding allows moving logical groups of tables to new keyspaces to isolate workloads without changing application connection strings.                               |
|  11 | Resharding redistributes data across a new set of shards within a keyspace to address hotspots or balance load, supporting both increasing and decreasing shard counts.       |
|  12 | A live demo demonstrated resharding a single shard into two, resulting in doubled QPS throughput and reduced query latency after traffic cutover.                             |
|  13 | During traffic switching, VTGates buffer queries to ensure consistency, causing a brief latency spike but preventing errors.                                                  |
|  14 | VDiff provides a consistent snapshot comparison to verify data integrity during migrations or resharding operations.                                                          |
|  15 | Materialized views enable cross-keyspace joins for business intelligence, while the VStream API supports Change Data Capture for tools like Debezium and Airbyte.             |
|  16 | Vitess clusters can span multiple Kubernetes clusters or regions to support local reads and disaster recovery, with considerations for network latency and egress costs.      |
|  17 | Traffic routing prefers availability zones to minimize cross-AZ network costs, with load balancers directing queries to VTGates in the same zone.                             |

# Video

[![Video thumbnail](https://img.youtube.com/vi/F4B6bckiio0/hqdefault.jpg)](https://www.youtube.com/watch?v=F4B6bckiio0)

[Watch on YouTube](https://www.youtube.com/watch?v=F4B6bckiio0)
