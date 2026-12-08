---
layout: default
title: "A Decade of AI on Kubernetes:... Valentina R., Alexander P., Christian H., Shivay L. & David A."
nav_order: 145
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Kubeflow, originally conceived in 2016 to simplify AI workloads on Kubernetes, has evolved into a CNCF graduated project that provides a comprehensive, open-source platform for end-to-end machine l..."
resource: "https://www.youtube.com/watch?v=FX_zVCatK_w"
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

Kubeflow, originally conceived in 2016 to simplify AI workloads on Kubernetes, has evolved into a CNCF graduated project that provides a comprehensive, open-source platform for end-to-end machine learning.
The project’s initial release was minimal, focusing on Jupyter Notebooks, TensorFlow CRDs, and KServe, but it has since expanded into a diverse ecosystem including Pipelines, Trainer, Spark, and Katib, supported by a robust community and governance structure.
Recent developments emphasize enhanced user experiences, such as real-time DAG visualization in KFP 2.18, a streamlined local execution environment, and significant security improvements, including the remediation of hundreds of CVEs and the removal of the MLMD microservice in version 3.0.
Looking ahead, Kubeflow is integrating agentic capabilities through MCP servers and semantic operators to ensure secure, bounded AI interactions, while also introducing cost-saving features like reusable tensor caches and elastic training jobs.
The community continues to drive innovation by unifying SDKs, improving deployment flexibility via Helm charts, and inviting contributions to sustain Kubeflow as a neutral, scalable home for AI development.

# Main Points

|   # | Main point                                                                                                                                                                             |
| --: | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | Kubeflow originated in 2016 as an idea to simplify complex AI workloads on Kubernetes, initially launching with Jupyter Notebooks, TensorFlow CRD, and KServe.                         |
|   2 | Early adoption by companies like Bloomberg, CaiCloud, and Red Hat helped scale the initial release, which was designed to be small and focused on reducing ML friction.                |
|   3 | The project evolved to provide abstractions that allow data scientists to focus on models and pipelines without managing Kubernetes primitives like ingress or stateful sets.          |
|   4 | Kubeflow achieved CNCF graduated status in July 2026, a process requiring multiple independent adopters, security best practices, and rigorous governance reviews.                     |
|   5 | The CNCF graduation involved cleaning up blind spots, clarifying governance structures, and ensuring the project was not dependent on a single vendor.                                 |
|   6 | Kubeflow Pipelines 2.18 introduced real-time DAG visualization, enabling instantaneous feedback during authoring and improving integration with agentic development environments.      |
|   7 | A new local execution experience for Kubeflow Pipelines allows users to run pipelines without a Kubernetes cluster, using SQLite for metadata and file system storage for artifacts.   |
|   8 | Kubeflow Pipelines 3.0 consolidates driver pods into a single pod per run, halving the number of pods and reducing pressure on the Kubernetes API.                                     |
|   9 | Version 3.0 removes the MLMD microservice and database, integrating execution, tracking, and lineage directly into the native API server for better security and maintainability.      |
|  10 | The project has significantly improved security by resolving 81 advisories and remediating 292 CVEs, with only two medium CVEs remaining for the 3.0 release.                          |
|  11 | Release processes have been automated with a dedicated CLI, reducing release times from weeks to same-day patches for critical issues.                                                 |
|  12 | The Unified SDK brings training, optimization, model management, Spark, and pipelines behind a single Python interface, passing one million downloads on PyPI.                         |
|  13 | Notebooks are becoming more flexible with features like turnkey SSH access, pause and resume capabilities, and standalone deployments without the full Kubeflow distribution.          |
|  14 | New features include a reusable tensor cache to save GPU costs during data preparation and elastic training jobs that adjust size based on workload.                                   |
|  15 | Katib introduces a new optimization job API for hyperparameter tuning, allowing users to define search spaces and trial budgets for better experimentation.                            |
|  16 | The Spark operator is being enhanced for interactive use, including automatic GPU allocation, session lifecycle management, and gateway support through the Spark UI.                  |
|  17 | The Hub, formerly the model catalog, is expanding to include tools and skills with git-backed versioning for provenance and security.                                                  |
|  18 | Agent integration is being developed with bounded security using Kubernetes resources, including an official Kubeflow MCP server and a semantic operator for deterministic guardrails. |
|  19 | The community distribution now offers experimental Helm charts for easier installation, upgrading, and downgrading of selected components.                                             |
|  20 | The Kubeflow community invites contributions from engineers and non-technical users, emphasizing that all contributions help sustain and grow the project.                             |

# Video

[![Video thumbnail](https://img.youtube.com/vi/FX_zVCatK_w/hqdefault.jpg)](https://www.youtube.com/watch?v=FX_zVCatK_w)

[Watch on YouTube](https://www.youtube.com/watch?v=FX_zVCatK_w)
