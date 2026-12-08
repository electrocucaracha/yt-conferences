---
layout: default
title: "Going Cloud Native in Baseball - Matt Dering & Long Nguyen, Philadelphia Phillies"
nav_order: 4
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Matt Dearing and Long, software engineers for the Philadelphia Phillies, presented their journey toward cloud-native infrastructure to support a team of 25 data scientists with variable technical s..."
resource: "https://www.youtube.com/watch?v=0edEo-iWJiY"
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

Matt Dearing and Long, software engineers for the Philadelphia Phillies, presented their journey toward cloud-native infrastructure to support a team of 25 data scientists with variable technical skills.
They addressed initial challenges such as a monolithic codebase, outdated Python versions, and manual resource management on pre-allocated VMs by implementing a siloed containerization system using Docker and Kubernetes.
To streamline model productionization, they developed standardized inference and expandability protocols that allow analysts to deploy models as scalable services via KServe and Kubeflow, enabling complex, composable inference pipelines without requiring deep infrastructure knowledge.
Additionally, they migrated their ETL processes from brittle, loosely coupled batch scripts to a KNative event-driven architecture, which improved scalability, reduced costs through auto-scaling, and allowed for real-time data processing.
The team emphasized that while the technical implementation was manageable, the primary challenge lay in changing user behavior and achieving adoption, which was ultimately successful as analysts began to appreciate the ease of deploying and managing their models.

# Main Points

|   # | Main point                                                                                                                                                                                                                  |
| --: | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | Matt Dearing and Long are software engineers on the ML engineering team for the Philadelphia Phillies, supporting approximately 25 data scientists and 13 software engineers.                                               |
|   2 | The team operates in a 95% Python and 98% cloud environment, utilizing 100% Google Cloud Platform (GCP) resources due to an MLB agreement.                                                                                  |
|   3 | Initial infrastructure challenges included a monorepo structure with a single Docker image, which prevented Python upgrades beyond version 3.9 and caused dependency conflicts between web services and statistical models. |
|   4 | To resolve dependency issues, the team implemented a siloing system using Cookiecutter templates, allowing each project to have its own Dockerfile and dependencies while sharing common code.                              |
|   5 | Long-running jobs previously ran on pre-allocated VMs with manual GPU management and clunky resource provisioning via Chef, leading to frequent SSH key errors and inability to upgrade software.                           |
|   6 | The team migrated workloads to Kubernetes, enabling templated job execution, GPU provisioning, auto-scaling via GKE, and distributed workloads using Kubray.                                                                |
|   7 | Analysts often provided bespoke Python scripts with no standardized interface, making productionization difficult due to variable technical abilities and lack of sanitized entry points.                                   |
|   8 | A standardized model interface was developed with inference and explainability protocols, allowing analysts to maintain flexibility while enabling automated hyperparameter tuning via Kubray.                              |
|   9 | Surrogate modeling is being implemented to handle live inference for models that are too slow for real-time use, while batch processing handles the full model runs.                                                        |
|  10 | Inference services are deployed using KServe, providing auto-scaling, canary rollouts, and model revisions, allowing models to be composed into complex pipelines involving up to ten different projections models.         |
|  11 | A lightweight framework was created to transform analyst Python classes into FastAPI servers deployed in Kubernetes, featuring automated client generation, type-level validation, and schema compatibility checks.         |
|  12 | The team supports streaming columnar Arrow data end-to-end to handle large analytical workloads efficiently.                                                                                                                |
|  13 | Legacy ETL pipelines consisted of loosely coupled Python scripts writing to MySQL, requiring manual scheduling and taking up to two weeks to reprocess historical data after bugs were found.                               |
|  14 | The team is migrating to a KNative stack, utilizing Functions for extraction and validation, Eventing for dependency coordination, and Serving for scalable, event-driven processing.                                       |
|  15 | KNative allows for federated reprocessing of data across multiple nodes with auto-scaling, eliminating the need for single-node, long-running batch jobs and reducing costs.                                                |
|  16 | The new event-driven architecture enables live data processing, allowing the team to deprecate batch pipelines and handle asynchronous data updates from providers like MLB more effectively.                               |
|  17 | Adoption of the new platform required significant effort to convince analysts to move away from Jupyter notebooks, which were officially deprecated in favor of the standardized infrastructure.                            |
|  18 | The team maintains vendor-agnostic abstractions to easily swap underlying technologies, such as updating data frame backends with a single line of code.                                                                    |
|  19 | Remaining pain points include cloud provider limitations, auto-scaling configurations, and occasional peculiar issues with libraries like scikit-learn, despite raising the overall technical bar for the team.             |

# Video

[![Video thumbnail](https://img.youtube.com/vi/0edEo-iWJiY/hqdefault.jpg)](https://www.youtube.com/watch?v=0edEo-iWJiY)

[Watch on YouTube](https://www.youtube.com/watch?v=0edEo-iWJiY)
