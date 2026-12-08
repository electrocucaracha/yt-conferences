---
layout: default
title: "From ListenerSets to eBPF Plugins: Cilium's... Christine Kim, Katie Meinders & Hadrien Patte"
nav_order: 134
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Cilium 1.20, released in July 2025, introduces significant enhancements to networking, security, and observability for cloud-native workloads, including NetKit auto mode for faster pod connectivity..."
resource: "https://www.youtube.com/watch?v=U1AbN6SOR_c"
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

Cilium 1.20, released in July 2025, introduces significant enhancements to networking, security, and observability for cloud-native workloads, including NetKit auto mode for faster pod connectivity and support for Kubernetes standard MCS API and Cluster Network Policy.
A major focus of the release is IPv6 support for AWS ENI IPAM, a feature that took four years to develop due to architectural constraints in how the Cilium agent and operator communicated IP addresses; this was resolved by adopting the CIDR-based communication model from the multipool IPAM mode to handle the massive address space of IPv6 prefixes.
Additionally, Cilium 1.20 advances Gateway API support to version 1.6, adding features such as external authentication (X-Auth), TCP and UDP routes, and listener sets to improve scalability and security for large-scale deployments.
The session also highlights Tetragon 1.8, the project’s largest release to date, which introduces stateful policies, command-line filtering, and runtime function replacement to enable immediate threat mitigation without application restarts.
Finally, the presenters discussed community updates, including the launch of the Certified Kubernetes Network Engineer program, new production case studies from companies like Splunk and Preferred Networks, and upcoming events such as the eBPF Summit Security Edition.

# Main Points

|   # | Main point                                                                                                                                                                             |
| --: | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | Cilium is a graduated CNCF project using eBPF for networking, security, and observability, with over 10 years of development history.                                                  |
|   2 | The project includes Tetragon for runtime security and Hubble for network observability, forming a complete networking layer for cloud-native workloads.                               |
|   3 | Cilium 1.20, released in July, introduced NetKit auto mode, which automatically selects between NetKit and veth pairs based on machine capabilities.                                   |
|   4 | The release added support for the Kubernetes MCS API and Cluster Network Policy standards alongside Cilium's native implementations.                                                   |
|   5 | Z-Tunnel mTLS is now in beta, providing encrypted traffic between pods including on the same node, replacing the deprecated Zilliqa mutual authentication feature.                     |
|   6 | Gateway API support was upgraded from version 1.4 to 1.6, adding external authentication, listener sets, and support for non-HTTP traffic like databases and DNS.                      |
|   7 | The Cilium CNI binary size was reduced by five times, decreasing from 77 megabytes to 16 megabytes to improve storage efficiency at scale.                                             |
|   8 | Tetragon 1.8 introduced stateful policies, command line filtering, and runtime function replacement to block threats without restarting applications.                                  |
|   9 | IPv6 support for AWS ENI IPAM was added in Cilium 1.20, a feature requested since 2022 that took four years to implement due to architectural constraints.                             |
|  10 | The IPv6 implementation challenge arose because the agent-operator communication protocol could not handle the massive number of IPs in an IPv6 /80 prefix.                            |
|  11 | The solution reused the multipool IPAM mode communication style, which uses CIDR blocks instead of individual IP lists, enabling efficient IPv6 prefix delegation.                     |
|  12 | Gateway API improvements include X-Auth for centralized HTTP authentication, TCP and UDP routes for L4 traffic, and listener sets to support more than 64 listeners per gateway.       |
|  13 | Listener sets allow application developers to manage their own TLS certificates, providing clear delineation between cluster operators and application teams.                          |
|  14 | Cilium Con North America took place recently, with upcoming events scheduled in Barcelona and additional talks on DRA features and enterprise usage.                                   |
|  15 | The Certified Kubernetes Network Engineer program is now live, covering Cilium and other networking projects, developed with contributions from Isovalent and Microsoft.               |
|  16 | Production case studies show companies like Preferred Networks and Splunk using Cilium and Tetragon at scale, with Splunk reporting significant CPU and memory utilization reductions. |
|  17 | The eBPF Foundation has added new members including Toyota and Meta, launched a new eBPF landscape, and offers academic grants and community programs.                                 |
|  18 | A series of technical blogs with Cloudflare on eBPF usage is available on eBPF.io, providing deep insights into their implementation strategies.                                       |
|  19 | Community involvement is encouraged through developer meetings, a contributor ladder, and upcoming eBPF Summit Security Edition events focused on security topics.                     |

# Video

[![Video thumbnail](https://img.youtube.com/vi/U1AbN6SOR_c/hqdefault.jpg)](https://www.youtube.com/watch?v=U1AbN6SOR_c)

[Watch on YouTube](https://www.youtube.com/watch?v=U1AbN6SOR_c)
