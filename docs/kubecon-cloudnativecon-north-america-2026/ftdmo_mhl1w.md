---
layout: default
title: "Kubernetes under Fire: Igniting Performance and Burning Through... Andrew Collins, Red Hat"
nav_order: 276
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Andrew Collins, a Kubernetes performance and scalability engineer at Red Hat, introduces CubeBurner as a Go-based tool designed to help users diagnose and prevent scalability issues in their clusters."
resource: "https://www.youtube.com/watch?v=fTdMO_MhL1w"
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

Andrew Collins, a Kubernetes performance and scalability engineer at Red Hat, introduces CubeBurner as a Go-based tool designed to help users diagnose and prevent scalability issues in their clusters.
The tool allows users to create, delete, and churn Kubernetes resources based on YAML configurations, while simultaneously collecting metrics from Prometheus and storing them in formats such as JSON, OpenSearch, or Prometheus TSDB chunks.
Recent updates to CubeBurner include features like scaffolded YAML configurations, the ability to collect p-profs from cluster components, resource grouping for ordered application, and incremental load strategies that ramp up resources gradually.
Collins highlights that CubeBurner is widely used within the community for testing various projects, including OVN Kubernetes, self-node remediation operators, topology-aware scheduling, and KubeVirt.
By enabling users to generate load in a lab environment to understand platform limits, CubeBurner helps ensure that production deployments are performed with confidence and stability.

# Main Points

|   # | Main point                                                                                                                         |
| --: | ---------------------------------------------------------------------------------------------------------------------------------- |
|   1 | Andrew Collins from Red Hat presents CubeBurner, a tool for Kubernetes performance and scalability testing.                        |
|   2 | The tool addresses scalability issues by allowing users to build simple reproducers for unexpected cluster problems.               |
|   3 | CubeBurner is a Go Lang tool that creates and deletes Kubernetes resources using YAML configurations.                              |
|   4 | It can churn resources by creating or deleting them in loops based on resource count or percentage.                                |
|   5 | The tool collects metrics from Prometheus and writes them to JSON files, OpenSearch, localStorage, or Prometheus TSDB chunks.      |
|   6 | New features include scaffolded YAML configs that can be overridden with flags.                                                    |
|   7 | Users can collect p-profs from Kubelet, CRI-O, or DaemonSet pods running in the cluster.                                           |
|   8 | Resources can be grouped into waves or groups to apply in a precedent order.                                                       |
|   9 | Incremental load functionality allows resources to ramp up gradually using at least two strategies.                                |
|  10 | CubeBurner is used within the Red Hat community for testing OVN Kubernetes and self-node remediation operators.                    |
|  11 | The tool supports testing schedulers through Topology Aware Scheduling and Cluster Autoscaler.                                     |
|  12 | It is utilized for KubeVirt VM scale testing and storage CSI certifications.                                                       |
|  13 | Papers have been written about the tool's application in the Kubernetes ecosystem.                                                 |
|  14 | The recommended workflow involves building a lab, generating load, and understanding platform limits before production deployment. |
|  15 | CubeBurner is intended for testing in lab environments rather than production systems.                                             |
|  16 | Additional information is available at the Project Pavilion, Kubernetes Slack, and the project's GitHub repository.                |

# Video

[![Video thumbnail](https://img.youtube.com/vi/fTdMO_MhL1w/hqdefault.jpg)](https://www.youtube.com/watch?v=fTdMO_MhL1w)

[Watch on YouTube](https://www.youtube.com/watch?v=fTdMO_MhL1w)
