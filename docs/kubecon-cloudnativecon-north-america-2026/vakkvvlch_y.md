---
layout: default
title: "ListenerSets: Ingress → Gateway API - Isaac Wilson, The Trade Desk & Karol Szwaj, Kubermatic"
nav_order: 212
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Carlos Fai and Isaac Wilson, maintainers of Envoy Gateway, discuss the migration from Ingress to the Gateway API, highlighting the limitations of Ingress regarding shared proxy safety and the retir..."
resource: "https://www.youtube.com/watch?v=VAkkvVLch_Y"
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

Carlos Fai and Isaac Wilson, maintainers of Envoy Gateway, discuss the migration from Ingress to the Gateway API, highlighting the limitations of Ingress regarding shared proxy safety and the retirement of the Ingress NGINX controller.
They explain that while Envoy Gateway introduced a "Merge Gateways" feature to allow multiple teams to share a single Envoy proxy fleet, this solution was specific to Envoy Gateway and required careful validation to prevent conflicts.
To provide a more robust and community-standard solution, the Gateway API introduced "Listener Sets" in version 1.5, which offer an additional layer for sharing resources and breaking down responsibilities between infrastructure and application teams.
Listener Sets allow multiple teams to manage distinct sets of listeners that attach to a single gateway object, simplifying ownership models and reducing configuration conflicts.
Consequently, the maintainers recommend that users switch from Merge Gateways to Listener Sets, as the latter offers a better pattern for high-scale environments and is the future direction for the project, with Merge Gateways planned for deprecation.

# Main Points

|   # | Main point                                                                                                                                                       |
| --: | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | Carlos Fai from Kubermatic and Isaac Wilson from Elastic are Envoy Gateway maintainers discussing listener sets and migration from Ingress to Gateway API.       |
|   2 | Platform owners face challenges sharing ingress traffic safely because Ingress objects merge into a single proxy, allowing any team to claim any hostname.       |
|   3 | The Ingress NGINX controller is frozen with no new features, ongoing CVEs, and recurring annotation injection issues despite maintenance efforts.                |
|   4 | Gateway API provides isolation by design, using Kubernetes native RBAC to split ownership across Gateways, Gateway Classes, or specific routes.                  |
|   5 | Gateway API allows explicit attachment across namespaces, enabling administrators to allow or exclude specific namespaces for better security.                   |
|   6 | Envoy Gateway implemented a Merge Gateways feature three years ago to allow application teams to share infrastructure under the same Gateway Class.              |
|   7 | By default, Envoy Gateway runs separate Envoy proxy fleets for each Gateway, but Merge Gateways consolidates them into a single fleet.                           |
|   8 | Enabling Merge Gateways requires setting mergeGateways to true in the EnvoyProxy spec and linking it to the GatewayClass.                                        |
|   9 | The Envoy Gateway controller reads this configuration to set up the Envoy fleet for all listeners, creating one service with a reserved IP and load balancer.    |
|  10 | Benefits of Merge Gateways include easier DNS configuration, simplified scaling and upgrades, and the ability for teams to own their Gateways and routes.        |
|  11 | Trade-offs of Merge Gateways include the requirement for unique port, hostname, and protocol tuples across Gateways to prevent collisions.                       |
|  12 | Fleet settings are defined at the Gateway Class level rather than per team, and shared infrastructure means failures can have a broader blast radius.            |
|  13 | Listener Sets were introduced in Gateway API v1.5 as a community standard to provide an additional layer for breaking down responsibilities.                     |
|  14 | Listener Sets allow teams to manage sets of listeners that attach to a single Gateway object, reducing complexities like listener limits and hostname conflicts. |
|  15 | This approach allows infrastructure teams to own the core Gateway while application teams manage their specific Listener Sets.                                   |
|  16 | The Listener Set manifest is similar to the Gateway resource but offers more flexibility in resource sharing and ownership models.                               |
|  17 | A single Listener Set can be attached to multiple Gateways if desired, providing additional benefits in resource sharing.                                        |
|  18 | Envoy Gateway recommends users switch from Merge Gateways to Listener Sets because the latter is part of the core API and avoids specific conflicts.             |
|  19 | The maintainers plan to deprecate Merge Gateways in the future, making Listener Sets the preferred pattern for users migrating from Ingress.                     |
|  20 | Listener Sets offer a better experience for high-scale environments with many routes compared to the Merge Gateways approach.                                    |

# Video

[![Video thumbnail](https://img.youtube.com/vi/VAkkvVLch_Y/hqdefault.jpg)](https://www.youtube.com/watch?v=VAkkvVLch_Y)

[Watch on YouTube](https://www.youtube.com/watch?v=VAkkvVLch_Y)
