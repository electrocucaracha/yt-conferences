---
layout: default
title: "SIG Network Intro and Updates - Surya Seetharaman, Guilherme Cassolato, Austin Abro & Bowei Du"
nav_order: 262
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "This presentation provides a comprehensive overview of the Kubernetes SIG Network, detailing its scope, leadership, and key subprojects such as Gateway API, Network Policy, and Multinational networ..."
resource: "https://www.youtube.com/watch?v=wtETml_GyQ0"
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

This presentation provides a comprehensive overview of the Kubernetes SIG Network, detailing its scope, leadership, and key subprojects such as Gateway API, Network Policy, and Multinational networking.
Significant updates in Kubernetes core include the graduation of several features to GA, the deprecation of legacy APIs like Endpoints and IPVS mode, and the promotion of nftables as the default kube-proxy mode in version 1.40, which introduces improved security and performance through direct kernel interactions.
The Gateway API subproject has released versions 1.5 through 1.7, achieving maturity for TLS, TCP, and UDP routes, while the Network Policy subproject celebrated the release of Cluster Network Policy v1 beta 1, unifying previous CRDs and moving closer to v1 stability.
Additionally, the SIG highlighted advancements in AI-related networking, including the Inference Extension and Kube Agentic Networking, and shared insights from a structured survey of subproject maintainers that identified needs for faster API reviews, better communication, and reduced bus factor risks.
The session concluded with an invitation for new contributors to engage with the community, emphasizing that product direction and feedback are as valuable as code contributions, and encouraging participation in biweekly meetings and Slack channels to influence the project’s future.

# Main Points

|   # | Main point                                                                                                                             |
| --: | -------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | SIG Network chairs include G and Mike, with technical leads Antonio, Dan, and Tim overseeing the scope of Kubernetes networking.       |
|   2 | The SIG owns six main areas: services, network policy, DNS, ingress and gateway, pod networking and IPAM, and network drivers and DRA. |
|   3 | Kubernetes core changes include GA status for validation cleanup caps and the ability to set hostnames available to pods.              |
|   4 | New alpha and beta features include support for node ports on localhost and the use of NF tables as the default kube-proxy mode.       |
|   5 | A new proposal introduces network isolated hermetic pods with no default networking, targeting agent and sandbox use cases.            |
|   6 | Deprecations include external IPs, kube-proxy IPVS mode, and the endpoints API, which is superseded by endpoint slices.                |
|   7 | Kube-proxy in version 1.40 defaults to NF tables, offering an opt-in TCP userspace proxy for localhost node ports to improve security. |
|   8 | NF tables provide performance benefits by using the netlink API directly instead of command-line tools for listing chains and sets.    |
|   9 | Gateway API reached maturity for TLS, TCP, and UDP routes, and a conformance wizard helps users find compatible implementations.       |
|  10 | A proposal for X backend and endpoint selectors aims to enhance how Kubernetes describes backends.                                     |
|  11 | The Ingress to Gateway project facilitates automatic migration from the Ingress API to the Gateway API.                                |
|  12 | Inference extension components, including the endpoint picker and body-based router, have moved to the LMD project.                    |
|  13 | The Kube Agentic Networking project focuses on access policies for agentic workloads and has had early releases.                       |
|  14 | Cluster Network Policy reached v1 beta 1, unifying previous admin and baseline CRDs after six years of development.                    |
|  15 | The Network Policy subproject is considering a Network Policy v2 and supports experimental features like FQDN in egress peers.         |
|  16 | Drainet implements the dynamic resource allocation API for network resources, supporting up to six cloud providers.                    |
|  17 | Multi-Network achieved v1 alpha 1 for the Pod Network Kind API, serving as a reference implementation for RI.                          |
|  18 | The CNI DRI driver subproject contributed to promoting CAP 4817 to GA for resource status propagation.                                 |
|  19 | External DNS released new versions with Gateway API alignment and a new FIPS image.                                                    |
|  20 | Ingress NGINX has been officially archived, and users are recommended to migrate to Ingress Gateway.                                   |
|  21 | CoreDNS is deprecated and will only receive security patches until at least Kubernetes 1.40.                                           |
|  22 | A structured survey of 22 subprojects revealed that AI is influencing the agenda of many projects and causing some overlap.            |
|  23 | The survey identified bus factor risks where projects are maintained by only one or two individuals.                                   |
|  24 | Maintainers requested faster API reviews and better communication across the SIG.                                                      |
|  25 | The SIG is working on improving API review throughput, archiving inactive repos, and addressing bus factor issues.                     |
|  26 | New contributors can use AI tools to understand codebases and align with existing patterns before implementing changes.                |
|  27 | Joining SIG Network meetings and Slack channels is encouraged for brainstorming and accessing maintainers directly.                    |
|  28 | Users migrating from IP tables to NF tables should benchmark performance, as IP tables remains supported for now.                      |

# Video

[![Video thumbnail](https://img.youtube.com/vi/wtETml_GyQ0/hqdefault.jpg)](https://www.youtube.com/watch?v=wtETml_GyQ0)

[Watch on YouTube](https://www.youtube.com/watch?v=wtETml_GyQ0)
