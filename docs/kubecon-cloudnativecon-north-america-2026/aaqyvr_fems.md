---
layout: default
title: "OptimizationJob: Hyperparameter... Aniket Shaha, Nutanix & Ricardo Aravena, CNCF / Nunchux AI"
nav_order: 29
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Ricardo Aravena presents a new first-class hyperparameter optimization feature in KubeFlow Trainer, designed to simplify the expensive and complex process of tuning machine learning models on Kuber..."
resource: "https://www.youtube.com/watch?v=aaqYVR_fems"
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

Ricardo Aravena presents a new first-class hyperparameter optimization feature in KubeFlow Trainer, designed to simplify the expensive and complex process of tuning machine learning models on Kubernetes.
By integrating the optimization logic directly into the existing training stack via a new Optimization Job CRD, this approach eliminates the need for separate systems like Katib, thereby reducing operational overhead and ensuring that trials are managed as standard training jobs with native metrics reporting.
The solution leverages the existing infrastructure for scheduling and resource management, allowing platform teams to maintain a single API and controller while still achieving real-time visibility into trial performance.
Although the initial release focuses on random search with a single objective and includes some limitations such as alpha feature gates and YAML-only configuration, it represents a significant step toward a more resilient and scalable AutoML experience.
The team is actively seeking community feedback to guide future enhancements, including smarter search algorithms, improved fault tolerance, and the development of a Python SDK for a more intuitive user experience.

# Main Points

|   # | Main point                                                                                                                                                   |
| --: | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
|   1 | KubeFlow Trainer introduces first-class hyperparameter optimization support via a new Optimization Job CRD.                                                  |
|   2 | The feature integrates directly into the existing KubeFlow Trainer, eliminating the need for a separate system like Katib.                                   |
|   3 | Hyperparameter tuning is expensive, with a single run involving multiple hyperparameters potentially consuming over 1,000 GPU hours.                         |
|   4 | The new approach requires the tuning system to reuse the existing training stack, simplify operations, and provide real-time visibility into winning trials. |
|   5 | Previous solutions like Katib required two separate installations, APIs, and external metric storage, increasing operational complexity for platform teams.  |
|   6 | Optimization Job is the next evolution of Katib, leveraging CAP 2779 which places training metrics directly in the Train Job status.                         |
|   7 | This design allows tuning to live inside the Trainer using the same suggestion engine and native Train Job API.                                              |
|   8 | The system operates by having trials write data to the Train Job status, which the controller reads to trigger suggestions and update trials.                |
|   9 | The demo showed that the system requires no external database, metrics collector, or second UI, relying solely on Train Jobs and one controller.             |
|  10 | Trials are standard Train Jobs that reuse existing infrastructure such as runtimes, JobSet, and the Kueue scheduler.                                         |
|  11 | Queuing works by applying queue labels to trial templates, ensuring trials are scheduled like any other Train Job.                                           |
|  12 | Waiting trials count toward the parallel trial limit, while the suggestion service runs outside user quotas.                                                 |
|  13 | Air-gapped environments require mirroring only one additional image: suggestion-optuna version 0.19.                                                         |
|  14 | Phase one is intentionally limited to random search with a single objective, and a single failed trial causes the entire job to fail.                        |
|  15 | Both the Optimization Job and Train Job Status feature gates are currently alpha and disabled by default.                                                    |
|  16 | The status field retains only the last metric value, requiring external tools like MLflow for full training curves.                                          |
|  17 | Configuration is currently YAML-only, with a Python SDK still in design to provide a better experience for data scientists.                                  |
|  18 | The feature shipped in Trainer 2.4, which is the recommended version for testing and providing feedback.                                                     |
|  19 | Future roadmap items include smarter search algorithms, early stopping, online metrics, and multiple objectives.                                             |
|  20 | Resilience improvements will include tolerating failed trials, keeping trial history, and supporting mutual TLS.                                             |
|  21 | Scalability efforts focus on developing a Python SDK for intuitive usage and sharing setup across trials.                                                    |
|  22 | The KubeFlow MCP server already supports kicking off Optimization Jobs, with ongoing work to migrate from the Katib API to the native Optimization Job API.  |
|  23 | Community engagement is encouraged through bi-weekly Trainer calls and the KubeFlow Trainer CNCF Slack channel.                                              |
|  24 | Documentation is available at trainer.kubeflow.org for users to explore the new features.                                                                    |

# Video

[![Video thumbnail](https://img.youtube.com/vi/aaqYVR_fems/hqdefault.jpg)](https://www.youtube.com/watch?v=aaqYVR_fems)

[Watch on YouTube](https://www.youtube.com/watch?v=aaqYVR_fems)
