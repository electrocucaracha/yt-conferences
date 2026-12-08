---
layout: default
title: "When Infrastructure Breaks in Production: How EarnIn Brought Testing... Priya Namasivayam, EarnIn"
nav_order: 182
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "At QCon, Priya from Earnin and Kyle from TestCube presented a solution for testing Kubernetes infrastructure to prevent silent failures that standard dashboard checks often miss."
resource: "https://www.youtube.com/watch?v=P7Rm_nhebpM"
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

At QCon, Priya from Earnin and Kyle from TestCube presented a solution for testing Kubernetes infrastructure to prevent silent failures that standard dashboard checks often miss.
They shared a case study where a cert-manager upgrade succeeded technically but broke customer logins due to a breaking change in certificate rotation, highlighting the gap between application-level shift-left testing and infrastructure validation.
To address this, they implemented a Kubernetes-native testing framework using TestCube, which defines tests as versioned Custom Resource Definitions (CRDs) triggered automatically by GitOps events like Flux reconciliation.
Kyle demonstrated this by deploying a cluster with various operators, running pre-upgrade validation workflows, and showing how the system detects breaking changes post-upgrade that would otherwise go unnoticed.
The session concluded with key takeaways on modeling tests as CRDs for portability, integrating alerts via Slack, and using the framework to enforce rigorous, continuous testing across sandbox, dev, and production environments to ensure infrastructure stability.

# Main Points

|   # | Main point                                                                                                                                                                        |
| --: | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | A cert-manager upgrade at Earnin caused a Sev 0 incident where customers could not log in despite all pods being up and dashboards showing green status.                          |
|   2 | The root cause was a behavioral change in cert-manager version 1.18, which rotated private keys instead of extending them, breaking the Linkerd service mesh certificate chain.   |
|   3 | The platform team identified a gap in infrastructure testing, noting that while application code had shift-left testing, infrastructure components lacked equivalent validation.  |
|   4 | The team adopted TestCube, a Kubernetes-native testing framework that uses Custom Resource Definitions (CRDs) to define tests and triggers as versioned YAML files.               |
|   5 | Infrastructure tests are integrated into the GitOps pipeline, triggering automatically on version changes via Flux reconciliation to ensure no manual checks are forgotten.       |
|   6 | The architecture allows test results to be sent to Slack, PagerDuty, or other incident management tools to provide immediate feedback on upgrade success or failure.              |
|   7 | A live demo replicated the cert-manager issue using a Kind cluster with operators like Flux, Linkerd, and Kyverno to show how silent failures occur after upgrades.               |
|   8 | TestCube runs test workflows as pods within the same Kubernetes cluster as the operators, ensuring tests execute in the exact environment where the infrastructure runs.          |
|   9 | Test artifacts, logs, and evidence are persisted in S3 buckets, enabling AI agents or engineers to troubleshoot issues and perform self-healing or rollbacks.                     |
|  10 | The demo showed that upgrading operators can introduce breaking changes, such as the removal of service monitors, which standard smoke tests might miss.                          |
|  11 | Key takeaways include modeling tests as CRDs for easy versioning, triggering tests on GitOps events, and ensuring portability across different GitOps pipelines.                  |
|  12 | The team recommends using AI to predict breaking changes before merging PRs and covering expected user flows to detect issues early in the development cycle.                     |
|  13 | TestCube supports a hub-and-spoke model where a central agent can manage tests across multiple clusters, including dev, stage, and production environments.                       |
|  14 | The testing strategy involves gating upgrades by running tests in sandbox environments first, then progressing through dev and stage before allowing changes to reach production. |
|  15 | Ephemeral environments can be generated using operators like BigCluster to test specific scenarios without maintaining separate pre-production infrastructure.                    |
|  16 | TestCube allows for workflow chaining, enabling combined application and infrastructure testing based on specific Kubernetes events or image updates.                             |
|  17 | Execution metadata, such as feature flags or trigger sources, can be attached to test runs to provide context for troubleshooting and AI-driven analysis.                         |
|  18 | The open-source TestCube project allows teams to run unlimited tests within their infrastructure limits, providing flexibility for complex validation scenarios.                  |

# Video

[![Video thumbnail](https://img.youtube.com/vi/P7Rm_nhebpM/hqdefault.jpg)](https://www.youtube.com/watch?v=P7Rm_nhebpM)

[Watch on YouTube](https://www.youtube.com/watch?v=P7Rm_nhebpM)
