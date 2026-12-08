---
layout: default
title: "Look Before You Leap: Preventing In-Motion K8s... Tom Ingleby & Rian Bogle, Agility Robotics"
nav_order: 115
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Ryan Bogle and Tom Ingleby from Agility Robotics describe their infrastructure for managing fleets of Digit humanoid robots, which operate in logistics and manufacturing environments."
resource: "https://www.youtube.com/watch?v=U54y8h4cGKE"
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

Ryan Bogle and Tom Ingleby from Agility Robotics describe their infrastructure for managing fleets of Digit humanoid robots, which operate in logistics and manufacturing environments.
To address the challenges of restrictive customer networks and variable latency, they utilize a platform built on K3s, a lightweight Kubernetes distribution running on the robots, coupled with GitOps and Argo CD for declarative, self-healing over-the-air updates.
A key innovation is the implementation of a custom admission controller, referred to as a "locomotion guard," which queries the robot’s real-time state to reject Kubernetes configuration changes if the robot is actively walking, thereby preventing critical software restarts that could cause the heavy robot to fall and damage itself or the facility.
This safety mechanism is part of a defense-in-depth strategy that includes out-of-band safety systems and strict change management windows aligned with robot idle times.
Additionally, the team manages connectivity constraints by pre-caching OCI images locally using tools like Quick and leveraging Teleport for secure, auditable, just-in-time access, ensuring reliable operations even in environments with limited bandwidth.

# Main Points

|   # | Main point                                                                                                                       |
| --: | -------------------------------------------------------------------------------------------------------------------------------- |
|   1 | Agility Robotics is a 10-year-old startup providing humanoid robots as a service, focusing on logistics and manufacturing.       |
|   2 | Digit is a highly autonomous robot designed for physical, repetitive tasks in challenging customer environments.                 |
|   3 | The company uses Kubernetes to manage software components, sensors, and actuators on robots and in the cloud.                    |
|   4 | Customer sites often have restrictive networks, limited bandwidth, and variable latency, requiring robust device management.     |
|   5 | Key platform requirements include encrypted connectivity, just-in-time access, unique device identity, and over-the-air updates. |
|   6 | The architecture uses K3s, a lightweight Kubernetes distribution, on robots running a read-only OS.                              |
|   7 | GitOps with Argo CD is used for declarative, self-reconciling state management and continuous deployment.                        |
|   8 | OCI images are deployed for all artifacts to ensure semantic versioning and metadata tracking.                                   |
|   9 | OpenTelemetry and Fluent Bit are used for metrics gathering and log transfer across the stack.                                   |
|  10 | Teleport provides secure tunneling, just-in-time access controls, auditing, and machine identity management.                     |
|  11 | MTLS authentication is implemented using SPIFFE certificates for secure communication between robots and cloud services.         |
|  12 | Running Kubernetes on a walking robot requires careful handling to avoid restarting critical software during operation.          |
|  13 | A custom admission controller, named Locomotion Guard, rejects Kubernetes changes if the robot is actively walking.              |
|  14 | This guard queries the robot's control software to determine its state, such as walking, charging, or idle.                      |
|  15 | Operators can create a temporary override via a ConfigMap to allow changes during active robot operation.                        |
|  16 | The system provides clear error feedback to operators when changes are rejected due to robot activity.                           |
|  17 | Safety is managed through a defense-in-depth approach, including out-of-band safety systems and firmware-level protections.      |
|  18 | The robot runs on an embedded OS with preloaded K3s and core images, using NVIDIA Jetson modules.                                |
|  19 | OS updates are handled via A/B partitioning, allowing safe rollback if issues occur after a reboot.                              |
|  20 | Simulation environments range from single-container control stacks to full-fidelity VMs with the complete robot stack.           |
|  21 | Image caching is managed using Quick to handle limited connectivity and ensure availability of core services.                    |
|  22 | In constrained environments, images can be side-loaded from operator devices to facilitate updates.                              |
|  23 | The admission controller currently fails open to avoid hindering experienced engineers but may fail closed in the future.        |
|  24 | Resource scheduling is highly prescriptive, with narrow definitions aligned to specific hardware and kernel tuning.              |

# Video

[![Video thumbnail](https://img.youtube.com/vi/U54y8h4cGKE/hqdefault.jpg)](https://www.youtube.com/watch?v=U54y8h4cGKE)

[Watch on YouTube](https://www.youtube.com/watch?v=U54y8h4cGKE)
