---
layout: default
title: "Why We Bet the Data Platform... Vara Bonthu, Ying Xiong, Rainie Li, Damon Cortesi & Padma Aradhyula"
nav_order: 270
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "At KubeCon, a panel moderated by Vara Bonthu from AWS featured engineers from Airbnb, Salesforce, Pinterest, and Apple Maps discussing their successful migrations of large-scale data workloads from..."
resource: "https://www.youtube.com/watch?v=hWYFEAjVTic"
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

At KubeCon, a panel moderated by Vara Bonthu from AWS featured engineers from Airbnb, Salesforce, Pinterest, and Apple Maps discussing their successful migrations of large-scale data workloads from legacy Hadoop clusters to Kubernetes.
Airbnb highlighted that completing their 100% migration of Spark, Flink, and AI workloads to Kubernetes improved modernization, cost efficiency, and flexibility, allowing for easier upgrades and fine-grained resource management.
Salesforce and Pinterest addressed specific challenges such as high pod churn from near-real-time jobs and the need for better isolation, with Pinterest noting that their new Kubernetes-based platform, Moka, achieved a 10% performance improvement and significant cost savings through dynamic routing and custom scheduling.
Apple Maps shared their hybrid cloud strategy, emphasizing the use of Kubernetes as a unified compute layer for batch, streaming, and ad-hoc queries, while overcoming initial skepticism regarding data locality and scalability issues.
The panelists also detailed how they are leveraging AI to enhance platform operations, including building multi-agent systems for automated troubleshooting, root cause analysis, and performance optimization, with Pinterest reporting that AI operations now resolve over 50% of issues.
Additionally, the discussion covered the adoption of specialized schedulers like Apache Unicorn for Spark and Volcano for AI training to optimize resource allocation and topology awareness, demonstrating that Kubernetes has become a stable and efficient foundation for both data and AI platforms.

# Main Points

|   # | Main point                                                                                                                                                             |
| --: | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | Airbnb completed its migration of Spark workloads to Kubernetes, achieving 100% adoption and shutting down legacy Hadoop clusters.                                     |
|   2 | Airbnb runs approximately 4 million Spark jobs weekly on Kubernetes, citing modernization, cost efficiency, and flexibility as key drivers for the migration.          |
|   3 | Salesforce migrated its Data Cloud Spark workloads from YARN-based clusters to Spark on EKS to improve elasticity and meet near-real-time SLAs.                        |
|   4 | Salesforce faces challenges with pod churn from thousands of short-duration Spark jobs, which places significant pressure on the Kubernetes API server.                |
|   5 | Pinterest built a next-generation big data platform called Moka on Kubernetes to process hundreds of petabytes of data daily with better isolation and access control. |
|   6 | Pinterest achieved a 10% improvement in Spark job performance and saved over 10% in annual infrastructure costs by migrating to Kubernetes.                            |
|   7 | Pinterest uses Apache Unicorn as a customized Kubernetes scheduler and Apache Carbon as a remote shuffling service for its data platform.                              |
|   8 | Apple Maps migrated its entire big data stack, including Spark, Flink, and Trino, to Kubernetes as part of a hybrid cloud strategy.                                    |
|   9 | Apple Maps addressed data locality and scalability issues by implementing shuffle services and working closely with users to optimize petabyte-scale jobs.             |
|  10 | Apple Maps leverages AI for infrastructure operations, including automatic failure handling, diagnosis, and performance optimization suggestions.                      |
|  11 | Pinterest developed an AI-powered multi-agent system for operations that uses MCP servers and semantic search to resolve over 50% of troubleshooting issues.           |
|  12 | Salesforce built an RCA agent for pager duty that performs triage, auto-remediation, and root cause identification using episodic and session memory.                  |
|  13 | Airbnb designed its Spark on Kubernetes platform to serve both humans and AI agents, providing structured JSON data for agents and UIs for humans.                     |
|  14 | Organizations use different schedulers based on workload needs, such as Apache Unicorn for Spark and Volcano for Ray training jobs to optimize topology awareness.     |
|  15 | Salesforce is evaluating KubeQueue and found that using bin-packing mode with the standard scheduler yielded a 20% cost optimization for Spark workloads.              |
|  16 | Pinterest uses Volcano for Ray training jobs to ensure gang scheduling within a single availability zone, increasing throughput by 30%.                                |
|  17 | Apple Maps uses KubeQueue as an orchestration layer for AI workloads, including training and inferencing on Kubernetes.                                                |
|  18 | Panelists noted that right-sizing Spark jobs remains a challenge, with strategies including tracking resource usage, using t-shirt sizing, and dynamic routing.        |
|  19 | Several organizations are in the early phases of testing accelerators like Comet and Gluten to improve Spark performance on Kubernetes.                                |
|  20 | Data storage strategies vary, with some databases running on Kubernetes and others on cloud providers like RDS, depending on the specific use case.                    |

# Video

[![Video thumbnail](https://img.youtube.com/vi/hWYFEAjVTic/hqdefault.jpg)](https://www.youtube.com/watch?v=hWYFEAjVTic)

[Watch on YouTube](https://www.youtube.com/watch?v=hWYFEAjVTic)
