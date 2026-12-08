---
layout: default
title: "One Recipe, Five Clouds, One Query: Portable GPU... Christopher Haar, Upbound & Yuan Chen, NVIDIA"
nav_order: 160
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "This session introduces Aker, an open-source project by NVIDIA and Upbound designed to simplify the provisioning and management of GPU clusters for AI workloads across various clouds and hardware p..."
resource: "https://www.youtube.com/watch?v=pTCXL6qwF6A"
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

This session introduces Aker, an open-source project by NVIDIA and Upbound designed to simplify the provisioning and management of GPU clusters for AI workloads across various clouds and hardware platforms.
The presenters explain that Aker addresses the complexity of configuring diverse GPU environments by providing a reproducible workflow that captures cluster state, generates standardized recipes, and produces deployable bundles for runtime components.
The tool supports both "day one" setup and "day two" operations, offering features such as drift detection, upgrade safety checks, and validation against Kubernetes AI conformance standards to ensure cluster reliability.
A live demonstration showcased the deployment of an inference runtime on an EKS cluster with GB300 accelerators, successfully hosting a large language model with verified performance metrics.
The speakers emphasized the importance of community contribution, inviting users to submit validated evidence reports to expand coverage across different cloud providers and accelerator types, thereby enhancing the project's ability to provide verified, conformant AI infrastructure configurations.

# Main Points

|   # | Main point                                                                                                                                                                                       |
| --: | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
|   1 | Aker is an open-source project that provides tooling to collect, share, and validate GPU runtime configurations for AI workloads across different clouds, hardware, and platforms.               |
|   2 | The project addresses the challenge of provisioning GPU clusters by organizing scattered knowledge into reproducible recipes that ensure correct driver, kernel, and application versions.       |
|   3 | Aker uses a layered overlay hierarchy to organize recipes, allowing for easy customization and extension across various cloud providers like EKS, GKE, and AKS.                                  |
|   4 | The workflow involves capturing cluster state, generating recipes, creating deployable bundles, deploying components, and validating the runtime configuration.                                  |
|   5 | Validation includes three phases: deployment validation to ensure components are ready, Kubernetes AI conformance checking, and performance testing for training and inference workloads.        |
|   6 | Aker supports day-two operations by providing APIs, command-line tools, and an operator to coordinate upgrades and changes safely across the cluster.                                            |
|   7 | The Aker query tool allows users to inspect desired configurations, compare driver versions across clouds, and identify component differences between environments.                              |
|   8 | Users can generate baselines of cluster states and use Aker diff to detect configuration drifts, which can be integrated into CI pipelines to fail on unexpected changes.                        |
|   9 | The Aker upgrade check feature assesses the safety of upgrading components by analyzing recorded transitions and providing risk assessments for version changes.                                 |
|  10 | Evidence reports allow users to submit validation results for specific cluster configurations, enabling the community to verify conformance and performance across multiple independent sources. |
|  11 | The project supports a wide range of GPU accelerators, from L40 to GB300, and various operating systems and service distributions.                                                               |
|  12 | Deployment is handled by existing tools such as Helm, Argo CD, Flux, Terraform, and Fleet, with Aker focusing on generating the necessary artifacts rather than acting as a deployer itself.     |
|  13 | The Aker community has grown to over 100 contributors from 25 different organizations, with more than half being external to NVIDIA.                                                             |
|  14 | The project encourages contributions of new recipes and evidence reports to broaden coverage and validate configurations for new cloud and accelerator combinations.                             |
|  15 | A live demo demonstrated deploying an inference runtime on an EKS cluster with GB300 accelerators, achieving over 30,000 tokens per second throughput.                                           |
|  16 | The demo included running a large language model using the Dynamo inference engine, showcasing the ability to host and interact with AI models on the configured cluster.                        |
|  17 | Aker does not handle teardown operations directly, relying on deployers for removal, though scripts exist in the repository for testing purposes.                                                |
|  18 | The project is actively developing additional checks and validation features to improve comprehensive coverage and support for autonomous agent scenarios.                                       |

# Video

[![Video thumbnail](https://img.youtube.com/vi/pTCXL6qwF6A/hqdefault.jpg)](https://www.youtube.com/watch?v=pTCXL6qwF6A)

[Watch on YouTube](https://www.youtube.com/watch?v=pTCXL6qwF6A)
