---
layout: default
title: "You don't have to migrate everything — Envoy is the Bridge... Michael Bolot & Aidan Carson, GEICO"
nav_order: 213
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: 'Michael Ballantyne and Aiden Carson from Geico describe their strategy for modernizing a large-scale enterprise infrastructure by bridging legacy "brownfield" environments with a new "greenfield" a...'
resource: "https://www.youtube.com/watch?v=ZIvx-maNMP8"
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

Michael Ballantyne and Aiden Carson from Geico describe their strategy for modernizing a large-scale enterprise infrastructure by bridging legacy "brownfield" environments with a new "greenfield" architecture.
To address the lack of consistent identity and the limitations of traditional ingress gateways for direct IP-based communication, they implemented Shuttle, an Envoy-based sidecar that provides strong mTLS identity to legacy workloads running on Kubernetes clusters and virtual machines.
This approach allows critical business applications to securely connect to the new cloud-native environment while maintaining compatibility with existing authentication methods.
Additionally, the team developed Warp, an explicit Envoy proxy that replaces expensive vendor-provided solutions to manage egress traffic to the open internet for both old and new workloads.
Central to this architecture is Taylor, an XDS configuration management server that distributes tailored, least-privilege configurations to all Envoy instances, enabling a unified and simplified REST API for developers to manage complex networking policies without needing to understand low-level proxy details.

# Main Points

|   # | Main point                                                                                                                       |
| --: | -------------------------------------------------------------------------------------------------------------------------------- |
|   1 | Michael Ballant and Aiden Carson are senior staff software engineers at Geico working on a modernization journey.                |
|   2 | Geico is building a greenfield architecture using a hybrid cloud layer three flat network with directly routable IPs.            |
|   3 | The new infrastructure uses Spire for strong identity backing Istio and Envoy sidecars for policy enforcement.                   |
|   4 | Critical business workloads still run in the old environment, requiring a bridge between legacy and new systems.                 |
|   5 | The legacy environment consists of self-hosted Kubernetes, multi-tenant managed Kubernetes, and Windows or Linux VMs.            |
|   6 | Legacy systems lack consistent authentication sources and are not compatible with mTLS-first security models.                    |
|   7 | Ingress gateways are used for HTTP traffic but are limited for direct IP addressability and do not upgrade legacy security.      |
|   8 | Shuttle is an Envoy-based solution that bridges legacy and new worlds by providing identity to legacy workloads.                 |
|   9 | Shuttle allows legacy workloads to connect to the greenfield while maintaining node addressability for databases like Cassandra. |
|  10 | Shuttle extends greenfield identity principles into the brownfield, enabling a graceful transition and dynamic DNS capture.      |
|  11 | Egress to the open internet was previously handled by an expensive vendor-provided proxy.                                        |
|  12 | Warp is an Envoy-based explicit proxy that replaces the vendor proxy for egress traffic from both old and new worlds.            |
|  13 | Warp supports legacy workloads using the explicit proxy pattern and new world workloads outside the mesh.                        |
|  14 | Taylor is an XDS config management server that unifies configuration for greenfield Istio and brownfield custom Envoy instances. |
|  15 | Taylor provides tailored, least-privilege configurations to reduce memory footprint and ensure secure identity-based access.     |
|  16 | A simplified REST API allows users to define access rules without managing complex Envoy or Kubernetes resources.                |
|  17 | Taylor converts simplified API inputs into specific configurations for Shuttle, Warp, and greenfield sidecars.                   |
|  18 | Envoy is deployed across ingress gateways, egress proxies, greenfield sidecars, and brownfield sidecars.                         |
|  19 | The unified networking API provides a simple interface for managing traffic across both legacy and modern environments.          |

# Video

[![Video thumbnail](https://img.youtube.com/vi/ZIvx-maNMP8/hqdefault.jpg)](https://www.youtube.com/watch?v=ZIvx-maNMP8)

[Watch on YouTube](https://www.youtube.com/watch?v=ZIvx-maNMP8)
