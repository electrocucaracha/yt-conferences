---
layout: default
title: "Stop AI Agents from Guessing SQL with Semantic Operator on Kubernetes - Manabu McCloskey, AWS"
nav_order: 73
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "The video introduces Semantic Operator, a new project designed to solve the problem of inconsistent answers from AI agents when querying business metrics like revenue or profit."
resource: "https://www.youtube.com/watch?v=M_kclmk2jqg"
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

The video introduces Semantic Operator, a new project designed to solve the problem of inconsistent answers from AI agents when querying business metrics like revenue or profit.
The presenter highlights that in a benchmark of 90 prompts, 28 answers were incorrect, demonstrating the need for a more reliable approach.
Semantic Operator allows users to define business metrics and database relationships using the vendor-neutral Apache ORC format, which is supported by major companies such as Databricks, Snowflake, and NVIDIA.
By applying this specification to a Kubernetes cluster, the operator executes queries against underlying engines like StarRocks or Trino, ensuring that agents rely on predefined metrics rather than generating their own SQL queries.
Additionally, the project includes a built-in governance model with integrations for Open Policy Agent and Apache Ranger to provide fine-grained access control over data columns, rows, and metrics.

# Main Points

|   # | Main point                                                                                                                                                              |
| --: | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | Inconsistent phrasing of business metric queries can lead to incorrect answers, with benchmarks showing 28 out of 90 prompts produced wrong results.                    |
|   2 | Semantic Operator is a new project designed to solve this problem by allowing users to define business metrics using the Apache ORC format.                             |
|   3 | The Apache ORC format is an incubating, vendor-neutral specification supported by companies such as Databricks, Snowflake, and NVIDIA.                                  |
|   4 | Users apply the metric specification to a Kubernetes cluster, enabling the operator to execute queries against underlying engines when agents request specific metrics. |
|   5 | The system currently supports StarRocks and Trino as execution engines, with the ability to easily add new engines in the future.                                       |
|   6 | The Apache ORC spec allows for the definition of metrics, SQL statements, and AI context to help agents deduce the correct metric for a given question.                 |
|   7 | Agents do not write SQL queries directly; instead, they read available metrics and context, while the Semantic Operator handles the actual execution.                   |
|   8 | A built-in governance model provides fine-grained control over access to specific columns, rows, and metrics.                                                           |
|   9 | The project includes integrations with Open Policy Agent (OPA) and Apache Ranger for access management.                                                                 |
|  10 | The project is in its early stages and seeks community contributions to help with its development.                                                                      |

# Video

[![Video thumbnail](https://img.youtube.com/vi/M_kclmk2jqg/hqdefault.jpg)](https://www.youtube.com/watch?v=M_kclmk2jqg)

[Watch on YouTube](https://www.youtube.com/watch?v=M_kclmk2jqg)
