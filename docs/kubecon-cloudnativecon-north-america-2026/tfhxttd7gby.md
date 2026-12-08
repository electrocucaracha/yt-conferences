---
layout: default
title: "What's New in OVN-Kubernetes? - Surya Seetharaman, Red Hat"
nav_order: 314
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Surya, an engineer at Red Hat, introduces OVN Kubernetes as a distinct CNCF sandbox project that differs significantly in architecture and features from the similarly named KubeOVN."
resource: "https://www.youtube.com/watch?v=tFHXtTd7gBY"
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

Surya, an engineer at Red Hat, introduces OVN Kubernetes as a distinct CNCF sandbox project that differs significantly in architecture and features from the similarly named KubeOVN.
The presentation highlights several key capabilities, including stable egress IPs, advanced security controls via network policies and egress firewalls, and user-defined networks that allow for isolated Layer 2 or Layer 3 logical switches to mimic traditional networking.
The project also supports BGP integration for improved throughput and data center connectivity, EVPN for multi-cluster and legacy network stretching, and static IP persistence for VMs running on KubeVirt.
Additionally, Surya notes that NVIDIA utilizes OVN Kubernetes in production for its hardware offload feature, which delegates OpenFlow processing to DPUs to achieve line-rate speeds and free up CPU resources for applications.

# Main Points

|   # | Main point                                                                                                                                          |
| --: | --------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | OVN Kubernetes is a distinct CNCF sandbox project separate from KubeOVN, differing significantly in architecture and features.                      |
|   2 | The project utilizes OVN and OVS at its core to provide pod networking via open flows.                                                              |
|   3 | Egress IPs provide stable IP addresses for pods, addressing the need for predictable addresses in firewall configurations.                          |
|   4 | Network policies, admin network policies, and baseline admin network policies allow for traffic blocking and policy overrides.                      |
|   5 | Egress firewall enables FQDN and hostname-based traffic control for pods.                                                                           |
|   6 | User-defined networks allow users to create isolated Layer 2 or Layer 3 logical networks, mimicking traditional subnet isolation.                   |
|   7 | Isolated networks can be connected using virtual routers to facilitate communication between different logical switches.                            |
|   8 | BGP integration with the no-overlay feature uses FRR on the data path to increase throughput by avoiding encapsulation overhead.                    |
|   9 | Pod IP routes can be imported and exported to top-of-rack routers, bridging data center and Kubernetes networking.                                  |
|  10 | EVPN support enables stretching tenant networks between Kubernetes clusters and on-site legacy networks for multi-cluster connectivity.             |
|  11 | The project supports live migration and static IPs for VMs running on KubeVirt, ensuring persistent IPs across reboots and restarts.                |
|  12 | Hardware offload capabilities allow NVIDIA DPUs to handle open flows and OVS, providing line-rate speed and freeing CPU resources for applications. |
|  13 | The project team is available for discussions at the project kiosk and via the CNCF Slack workspace.                                                |

# Video

[![Video thumbnail](https://img.youtube.com/vi/tFHXtTd7gBY/hqdefault.jpg)](https://www.youtube.com/watch?v=tFHXtTd7gBY)

[Watch on YouTube](https://www.youtube.com/watch?v=tFHXtTd7gBY)
