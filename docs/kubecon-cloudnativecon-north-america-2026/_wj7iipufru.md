---
layout: default
title: "Cloud Native Operators and You - Corey McGalliard, Akamai Cloud"
nav_order: 202
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Corey McGallaird, a platform engineer at Akamai and contributor to the CNCF, explains the Kubernetes operator pattern as a practical application of control theory."
resource: "https://www.youtube.com/watch?v=_Wj7IIpufrU"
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

Corey McGallaird, a platform engineer at Akamai and contributor to the CNCF, explains the Kubernetes operator pattern as a practical application of control theory.
He describes how operators utilize Custom Resource Definitions (CRDs) to define a desired state and controllers to continuously reconcile that state with the current reality, ensuring system stability.
To illustrate this concept, McGallaird conducts a live demonstration with three volunteers acting as an inflator, an enforcer, and an observability monitor, simulating how different components interact to maintain a specific number of balloons in a bucket.
This analogy highlights the continuous nature of control loops, where the system constantly adjusts to meet defined criteria, such as cost optimization or resource limits.
The talk concludes by discussing the benefits of using operators over simple configuration maps, specifically the ability to validate inputs through webhooks, and promotes the CNCF’s platform engineering community resources, including maturity models and best practices for building consistent cloud-native platforms.

# Main Points

|   # | Main point                                                                                                                                                                   |
| --: | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | The speaker, Corey McGallaird, builds an internal Kubernetes-based platform at Akamai and contributes to the CNCF platform engineering community.                            |
|   2 | Kubernetes operates on a control loop principle derived from control theory, which observes current state, compares it to desired state, and takes action to reconcile them. |
|   3 | The operator pattern, defined around 2016, consists of a Custom Resource Definition (CRD) and a controller.                                                                  |
|   4 | A CRD defines the desired state and is stored in ETCD, while the controller is a program that reconciles the current state with the desired state.                           |
|   5 | Controllers can manage resources inside the cluster or outside, such as virtual machines or databases.                                                                       |
|   6 | A live demonstration used volunteers to represent an inflator, an enforcer, and an observability monitor to illustrate the continuous reconciliation process.                |
|   7 | The inflator continuously works to maintain a specific number of balloons, representing the control loop's persistent nature.                                                |
|   8 | The enforcer validates that resource limits are not exceeded, while the observability monitor alerts when resources drop to zero.                                            |
|   9 | Operators allow for dynamic adjustments to desired states, such as reducing the number of replicas to lower costs.                                                           |
|  10 | Best practices for building operators include using small applications and consistent service management, often supported by operator frameworks.                            |
|  11 | CNCF projects like cert-manager and KubeRay utilize the operator pattern to manage certificates and AI workloads, respectively.                                              |
|  12 | Using operators provides a clearly defined API contract with validation capabilities, unlike config maps which lack validation.                                              |
|  13 | Validating and mutating webhooks in operators ensure that configurations meet software expectations, preventing errors from poorly defined YAML.                             |
|  14 | Operator frameworks do not enforce a single standard pattern, as implementation details vary by team and project.                                                            |
|  15 | The CNCF platform engineering community group offers resources including a maturity model, white papers, and a forthcoming paper on platform factors.                        |

# Video

[![Video thumbnail](https://img.youtube.com/vi/_Wj7IIpufrU/hqdefault.jpg)](https://www.youtube.com/watch?v=_Wj7IIpufrU)

[Watch on YouTube](https://www.youtube.com/watch?v=_Wj7IIpufrU)
