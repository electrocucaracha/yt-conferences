---
layout: default
title: "Beyond Provisioning: Multi-Tenancy, Rack Awareness,... Kashif Khan & Sunnatillo Samadov, Ericsson"
nav_order: 132
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Metal Cube, a CNCF incubating project for bare-metal provisioning in Kubernetes, has introduced three new features to address gaps in multi-tenancy, failure domain awareness, and declarative networ..."
resource: "https://www.youtube.com/watch?v=10Ft8fkDpr0"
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

Metal Cube, a CNCF incubating project for bare-metal provisioning in Kubernetes, has introduced three new features to address gaps in multi-tenancy, failure domain awareness, and declarative networking.
The multi-tenancy feature, currently in alpha, allows tenants to claim servers from a shared pool using Host Claims and Host Deploy Policies, eliminating the need to share sensitive BMC credentials across teams.
The failure domain feature ensures high availability by labeling bare-metal hosts with rack information, enabling Cluster API to spread control plane components across different physical racks to survive rack-level failures.
Additionally, the top-of-rack switch configuration feature automates network setup by using new Bare Metal Switch and Host Network Attachment resources to declaratively configure VLANs and port modes on switches during provisioning.
These features, supported by demos using Open vSwitch and standard Kubernetes APIs, aim to enhance security, resilience, and automation in bare-metal infrastructure management.

# Main Points

|   # | Main point                                                                                                                                                        |
| --: | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | Metal Cube is a CNCF incubating project that performs bare metal provisioning for Kubernetes using native APIs and YAML declarations.                             |
|   2 | The project recently introduced three key features: multi-tenancy, failure domain awareness, and declarative top-of-rack switch configuration.                    |
|   3 | Metal Cube utilizes a stack including the Cluster API provider, Bare Metal Operator, and OpenStack Ironic for hardware actuation and inspection.                  |
|   4 | Key objects in the stack include Bare Metal Host, Hardware Data, and Metal Cube Machine, which manage server lifecycle and inspection data.                       |
|   5 | Multi-tenancy addresses security issues by separating tenant requests from the shared pool of bare metal hosts to prevent unauthorized access to BMC credentials. |
|   6 | The multi-tenancy feature uses Host Claim and Host Deploy Policy custom resources to allow tenants to request servers based on label selectors.                   |
|   7 | Host Deploy Policies are defined by admins in the pool namespace to specify which tenant namespaces are allowed to claim specific hosts.                          |
|   8 | Failure domains ensure high availability by spreading control plane components across different physical racks to maintain quorum during rack failures.           |
|   9 | To implement failure domains, admins label Bare Metal Hosts with rack identifiers and define these domains in the Metal Cube cluster object.                      |
|  10 | The Cluster API controller selects appropriate racks for control planes, ensuring they are distributed across the defined failure domains.                        |
|  11 | Top-of-rack switch configuration automates the setup of VLANs and port modes on network switches during server provisioning and deprovisioning.                   |
|  12 | This feature uses Bare Metal Switch and Host Network Attachment custom resources to define switch credentials and port configurations.                            |
|  13 | The Bare Metal Operator passes network intents to Ironic, which uses the Netmiko Python library to configure switch ports via generic networking packages.        |
|  14 | Multi-tenancy is currently in alpha status and is available behind a feature gate in the Metal Cube project.                                                      |
|  15 | Failure domain support is available in Cluster API provider Metal Cube version v1.14.0 and is ready for user testing and feedback.                                |
|  16 | Network automation for switch port configuration is available behind a feature gate in Bare Metal Operator version v0.14.0.                                       |
|  17 | The Bare Metal Host object requires admin-provided BMC credentials and addresses, while Ironic handles power management and inspection.                           |
|  18 | The switch configuration feature supports multiple vendors through the Netmiko library, allowing for flexible network automation across different hardware.       |

# Video

[![Video thumbnail](https://img.youtube.com/vi/10Ft8fkDpr0/hqdefault.jpg)](https://www.youtube.com/watch?v=10Ft8fkDpr0)

[Watch on YouTube](https://www.youtube.com/watch?v=10Ft8fkDpr0)
