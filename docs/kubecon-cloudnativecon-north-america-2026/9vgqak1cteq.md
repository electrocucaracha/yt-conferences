---
layout: default
title: "All Things DRA in One Place: DRA Example Driver Deep Dive - Jon Huhn, Microsoft"
nav_order: 122
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "John Hugh, a software engineer at Microsoft, presents the DRA (Dynamic Resource Allocation) example driver as a comprehensive resource for developers to experiment with Kubernetes’ advanced hardwar..."
resource: "https://www.youtube.com/watch?v=9VGQAk1cTEQ"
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

John Hugh, a software engineer at Microsoft, presents the DRA (Dynamic Resource Allocation) example driver as a comprehensive resource for developers to experiment with Kubernetes’ advanced hardware scheduling features.
The driver simulates various devices, such as GPUs, CPUs, and network interfaces, allowing users to test complex scenarios like binding conditions, device health monitoring, and multi-driver coordination without requiring physical hardware.
Through live demonstrations, Hugh illustrates how to install the driver via Helm, validate resource claims using webhooks, and manage device states, highlighting its utility for both learning DRA concepts and developing production-ready drivers.
The example driver also serves as a reference implementation for best practices, including crash recovery and zero-downtime upgrades, and is utilized by other projects to verify their integration with DRA.
Hugh concludes by emphasizing that while DRA was designed for specialized hardware, its abstract nature allows for creative applications in general scheduling, and he encourages the community to contribute to the project’s ongoing evolution.

# Main Points

|   # | Main point                                                                                                                                                                |
| --: | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | DRA is a set of Kubernetes APIs enabling workloads to use specialized hardware like GPUs, TPUs, and network accelerators with complex scheduling criteria.                |
|   2 | DRA differs from device plugins by allowing workloads to express advanced requirements, such as multiple GPUs on the same high-bandwidth network fabric.                  |
|   3 | A DRA driver is a third-party component that translates device details into terms understandable by Kubernetes and container runtimes.                                    |
|   4 | The DRA example driver provides runnable examples for every DRA feature to help users and developers understand implementation and usage.                                 |
|   5 | DRA drivers discover devices and advertise them to Kubernetes through resource slice objects, keeping this information up to date.                                        |
|   6 | The example driver simulates various device types, including mock GPUs, CPUs, and network devices, using a concept called device profiles.                                |
|   7 | Drivers can feed device health information to the kubelet to help diagnose unhealthy pods, a feature simulated by the example driver.                                     |
|   8 | Resource claims can include driver-defined configuration that is validated by drivers using Kubernetes webhooks or validating admission policies.                         |
|   9 | Binding conditions allow drivers to signal device accessibility before pod binding, useful for devices attached over the network on demand.                               |
|  10 | The kubelet orchestrates pod startup, and DRA drivers respond to requests to prepare devices, typically via the Container Device Interface (CDI).                         |
|  11 | CDI configuration files describe OS-level interfaces, such as environment variables and device nodes, which container runtimes use to configure containers.               |
|  12 | Setting up a DRA-enabled environment is straightforward, requiring only a Kubernetes cluster and the installation of the example driver Helm chart.                       |
|  13 | The example driver validates resource claim configurations, such as GPU time-slicing intervals, to prevent continuous pod startup failures.                               |
|  14 | Device health status can be manually controlled via annotations on the driver's kubelet plugin pod to simulate unhealthy devices for testing.                             |
|  15 | The example driver can simulate multiple DRA drivers simultaneously, allowing for complex scenarios like aligning GPUs and network devices on the same PCIe route.        |
|  16 | Although the example driver manages synthetic devices, it is useful for learning DRA, developing new drivers, and verifying project integrations.                         |
|  17 | The driver leverages the DRA kubelet plugin helper library and includes build scripts, Helm charts, tests, and CI configuration to aid development.                       |
|  18 | The example driver demonstrates best practices for DRA driver development, including crash recovery, liveness probes, and zero-downtime rolling updates.                  |
|  19 | The repository includes nearly two dozen tested examples with step-by-step instructions for deploying manifests and understanding DRA features.                           |
|  20 | Projects use the example driver to test DRA integration, including Kubernetes documentation tests, cluster autoscaler tests, and AI conformance certification.            |
|  21 | The example driver covers most DRA feature gates, with a list of unimplemented features representing ongoing work and future development opportunities.                   |
|  22 | DRA is evolving into a general mechanism for describing and requesting resources, with use cases extending beyond specialized hardware to abstract scheduling assistance. |

# Video

[![Video thumbnail](https://img.youtube.com/vi/9VGQAk1cTEQ/hqdefault.jpg)](https://www.youtube.com/watch?v=9VGQAk1cTEQ)

[Watch on YouTube](https://www.youtube.com/watch?v=9VGQAk1cTEQ)
