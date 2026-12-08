---
layout: default
title: "Splitting the Monolith at Cloudera - Building... Soma Koltai, Cloudera & Ender Demirkaya, Uber"
nav_order: 326
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Cloudera modernized its data warehouse architecture by replacing a monolithic Go binary with Cadence to address critical issues with long-running tasks, network latency, and scalability in remote K..."
resource: "https://www.youtube.com/watch?v=OU128AzulIM"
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

Cloudera modernized its data warehouse architecture by replacing a monolithic Go binary with Cadence to address critical issues with long-running tasks, network latency, and scalability in remote Kubernetes deployments.
The transition was driven by the need for durability, fault tolerance, and high availability, as the previous "fire-and-forget" polling mechanism caused scaling limits and lacked reliable state management.
To facilitate a gradual migration, the team implemented a bridging layer that mimicked the Cadence client API, allowing them to refactor code into activity handlers and reuse them seamlessly once the full integration was complete.
Additionally, they developed a distributed leasing mechanism using Postgres to handle entity locking, ensuring that workflows could resume exactly where they left off after worker failures or server restarts.
This architectural shift significantly improved operational stability, eliminating pages caused by infrastructure disruptions and exposing underlying code quality issues that were subsequently resolved, ultimately resulting in a more resilient and maintainable system.

# Main Points

|   # | Main point                                                                                                                               |
| --: | ---------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | Cloudera Data Warehouse manages Hive, Impala, and Trino workloads in Kubernetes across public and private clouds.                        |
|   2 | Remote deployment scenarios face network latency and disruption issues that previously caused escalations and paging.                    |
|   3 | Cluster deployment and component setup processes took up to an hour, with failures requiring full retries.                               |
|   4 | The previous architecture used a single Go binary monolith with state-based locking and fire-and-forget asynchronous polling.            |
|   5 | Polling mechanisms hit scaling limits, creating a need for durability, scalability, and fault tolerance.                                 |
|   6 | Cadence was selected to provide distributed resilience, automatic retries, and high availability for long-running tasks.                 |
|   7 | Cadence allows stateless worker executions where state is natively stored, enabling automatic recovery from crashes.                     |
|   8 | Key Cadence concepts include domains for quotas, workflows as classes, activities as functions, and task queues for worker pools.        |
|   9 | Cadence ensures automatic retries for failed activities and workflows, with inputs and outputs restored for state recovery.              |
|  10 | Cloudera implemented distributed entity locking, context propagators, and logging integration on top of Cadence.                         |
|  11 | A bridging layer was created to mimic the Cadence client API, allowing parallel refactoring without full integration.                    |
|  12 | This bridge required implementing activity registration, timeouts, serialization, and panic handling in approximately 600 lines of code. |
|  13 | The bridging approach allowed the team to reuse activity handlers and context propagators when switching to Cadence.                     |
|  14 | Traditional locking was replaced with a leasing mechanism using time-to-live to handle worker failures and forgotten releases.           |
|  15 | The leasing service was implemented using a single Postgres insert call, providing sufficient stability for low-scale usage.             |
|  16 | Leases were tied to workflow contexts to automate refreshing and ensure automatic failover to other workers upon failure.                |
|  17 | The Cadence team implemented distributed semaphores to control concurrency for resource pools like GPUs based on user feedback.          |
|  18 | Infrastructure changes like node defragmentation no longer caused workflow failures or paging after migrating to Cadence.                |
|  19 | The migration process exposed architectural cracks related to multi-server workloads, resulting in improved code quality.                |
|  20 | Separating side effects from business logic was enforced by Cadence constraints, leading to better architectural practices.              |
|  21 | Operational stability improved significantly, reducing on-call incidents and making the system more reliable.                            |
|  22 | Cadence joined the CNCF in May of the previous year and is currently applying for incubation status.                                     |
|  23 | The Cadence team launched a free program to identify pain points in provisioning and operations to improve automation.                   |

# Video

[![Video thumbnail](https://img.youtube.com/vi/OU128AzulIM/hqdefault.jpg)](https://www.youtube.com/watch?v=OU128AzulIM)

[Watch on YouTube](https://www.youtube.com/watch?v=OU128AzulIM)
