---
layout: default
title: "Spark on Kubernetes: The Gap Between “It Works” and “It Works Well” - Damon Cortesi, Airbnb"
nav_order: 323
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Damon Cortesi from Airbnb presents the final stages of their migration to Spark on Kubernetes, announcing that they have successfully reached 100% completion and shut down their last legacy Hadoop ..."
resource: "https://www.youtube.com/watch?v=9cniJwd_XYA"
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

Damon Cortesi from Airbnb presents the final stages of their migration to Spark on Kubernetes, announcing that they have successfully reached 100% completion and shut down their last legacy Hadoop cluster.
The presentation details the significant technical challenges and solutions encountered across various infrastructure layers, including fixing a critical bug that leaked 250,000 ConfigMaps and optimizing etcd performance by reducing event TTLs and compaction intervals.
Cortesi explains how they addressed scheduler issues with Unicorn and Carpenter, resolved node health detection bugs caused by high pod churn, and mitigated network bottlenecks by adjusting Cilium identity limits and excluding Spark services from the Istio mesh.
Additionally, the talk covers the necessity of backporting specific patches to Spark 3 to handle executor failures and resource management, as well as the development of custom tooling like Spark Scout and an eBPF tracer to facilitate a seamless transition for users.
The core takeaway emphasized throughout the session is the importance of rigorous configuration checks and stress testing to handle the unique demands of batch workloads on Kubernetes.

# Main Points

|   # | Main point                                                                                                                               |
| --: | ---------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | Airbnb achieved 100% migration of its Spark fleet to Kubernetes, shutting down the last legacy Hadoop cluster.                           |
|   2 | The fleet handles approximately 1.4 petabytes of provisioned compute capacity and 4,300 concurrent applications.                         |
|   3 | Spark drivers act as controllers, managing the lifecycle of executor pods, config maps, and services.                                    |
|   4 | A bug caused a leak of 250,000 config maps, which was resolved by cleaning up orphaned resources.                                        |
|   5 | Reducing the etcd events TTL from one hour to 10 minutes significantly improved P99 latency and reduced object counts.                   |
|   6 | Fixing Argo CD configuration errors and reducing rollback history decreased etcd storage usage from 2GB to 0.28GB.                       |
|   7 | Enabling API priority and fairness and converting rate limit denials into queues prevented cluster outages caused by scheduler restarts. |
|   8 | Tuning the QPS of a custom reconciler resolved performance issues during peak pod creation rates of 460,000 per hour.                    |
|   9 | A Go bug in the Unicorn scheduler was fixed to stop it from requesting excessive capacity.                                               |
|  10 | Changing the Unicorn queue sort policy from FIFO to fair prevented dynamic allocation from starving other drivers.                       |
|  11 | A Node Problem Detector symlink bug in log rotation incorrectly marked healthy nodes as dead, causing unnecessary node removals.         |
|  12 | Increasing NPD memory limits and adjusting kubelet dead container caps resolved node health check failures.                              |
|  13 | Node disk throughput was increased from 250 megabytes per second to support Spark workload requirements.                                 |
|  14 | Ephemeral storage provisioning was optimized by attaching volumes only to the small percentage of jobs requiring large disk space.       |
|  15 | Cilium identity limits were managed by basing identities on a short allowlist of labels rather than all pod labels.                      |
|  16 | Spark headless services were excluded from the Istio mesh to reduce control plane stress.                                                |
|  17 | Several Spark 3 bugs were backported, including fixes for config map leaks and executor failure handling.                                |
|  18 | The maximum executor failure threshold was tuned to 50 to balance retry logic and queue stability.                                       |
|  19 | S3A connector behavior with versioned buckets created millions of delete markers, causing object storage listing failures.               |
|  20 | Spark event logs are structured JSON rather than standard logs, requiring specific handling for storage and retrieval.                   |
|  21 | Fluentbit was used to ship logs, but its long-line limit caused data loss for large Spark plans.                                         |
|  22 | Custom tools like Spark Scout and an eBPF tracer were built to aid in debugging and migration verification.                              |
|  23 | The migration involved 34 significant changes, most of which were minor configuration adjustments or small patches.                      |
|  24 | The core lesson for successful migration is to check configurations, stress test systems, and repeat the process.                        |

# Video

[![Video thumbnail](https://img.youtube.com/vi/9cniJwd_XYA/hqdefault.jpg)](https://www.youtube.com/watch?v=9cniJwd_XYA)

[Watch on YouTube](https://www.youtube.com/watch?v=9cniJwd_XYA)
