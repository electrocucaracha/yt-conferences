---
layout: default
title: "Managing Network Security in Multi-Tenant Environments with... Michael Bolot & Zaira Shaikh, GEICO"
nav_order: 325
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Michael Ballet and Zyra Shik from Geico present a solution for managing network security in multi-tenant environments using Istio and Cilium to address the complexities of their legacy infrastructu..."
resource: "https://www.youtube.com/watch?v=0msHPHXJF1s"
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

Michael Ballet and Zyra Shik from Geico present a solution for managing network security in multi-tenant environments using Istio and Cilium to address the complexities of their legacy infrastructure, which suffered from inconsistent policy enforcement, manual configuration, and complex topologies.
Their new system establishes a flat, globally routable IP space without NAT, enabling seamless cross-cluster and cross-provider communication while maintaining strict multi-tenancy and auditability required by financial regulations like NYDFS.
The architecture leverages Cilium’s BGP features to advertise pod IPs globally and uses a central API to distribute policies via data plane agents, abstracting away the need for users to understand specific Kubernetes or Istio APIs.
To handle authentication and authorization, the team integrates Spire for secure workload identity attestation and Istio for mTLS-based policy enforcement, while Cilium acts as a software firewall to block unauthorized traffic, including UDP and sidecar-bypass attempts, ensuring a secure default-deny posture.
This approach simplifies user experience by allowing self-service configuration through a unified REST API and Terraform provider, effectively solving issues of identity explosion and inconsistent enforcement that plagued their previous multi-layered security model.

# Main Points

|   # | Main point                                                                                                                                                              |
| --: | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | Geico's legacy infrastructure mixes VMs, Windows, Linux, and Kubernetes clusters, creating complex network security challenges.                                         |
|   2 | Current traffic control relies on disparate tools like Azure NSGs, on-prem firewalls, and Kubernetes network policies, leading to inconsistent enforcement.             |
|   3 | The lack of a unified policy definition makes it difficult to identify which rule blocks traffic, requiring manual inspection of every device on the path.              |
|   4 | Manual configuration management and complex network topologies involving multiple regions and providers increase operational friction and audit risks.                  |
|   5 | The new system aims for a flat, globally routable IP space without NAT, allowing any pod to communicate with any other pod across clusters.                             |
|   6 | Key goals include multi-tenancy, auditability for NYDFS compliance, and the ability to run complex applications like Cassandra and Kafka with direct IP addressability. |
|   7 | The architecture uses a central API server to distribute configuration to data plane agents on all workload clusters, ensuring consistent policy enforcement.           |
|   8 | Cilium's BGP features are used to advertise all pod IPs globally, ensuring every node has a route to every other pod regardless of location.                            |
|   9 | Multi-tenency is handled at the API layer for configuration isolation and at the runtime level for network security, bypassing Kubernetes RBAC complexities.            |
|  10 | A secure service registry is built using SPIRE for workload attestation and TLS certificate issuance, providing trusted identity for authentication.                    |
|  11 | Istio handles authorization policies based on SPIFFE IDs and manages cross-cluster routing via ServiceEntries and WorkloadEntries.                                      |
|  12 | Istio also selectively captures DNS traffic to allow users to define custom hostnames without relying on external DNS providers.                                        |
|  13 | End users interact only with a simplified REST API or Terraform provider, abstracting away Istio and Cilium implementation details.                                     |
|  14 | Cilium is used as a CNI plugin and software firewall to enforce Layer 3 and 4 policies, blocking UDP traffic other than DNS and preventing sidecar bypass.              |
|  15 | Cilium prevents identity explosion by using a single known constant label for pod identity instead of tracking all user-defined labels.                                 |
|  16 | A cluster-wide Cilium network policy allows TCP access to the flat IP space while blocking all other traffic, including internet access.                                |
|  17 | Cilium's default deny mode requires explicit allow rules for any pod selected by a policy, which can be unintuitive but ensures strict security.                        |
|  18 | Best practices include using Cilium audit mode to preview policy effects and Hubble for observability of pod communications.                                            |
|  19 | Operators must avoid blocking the Kubernetes API server or Cilium's internal gossip traffic to prevent cluster control plane failures.                                  |
|  20 | Cross-cluster endpoint discovery is managed via Kafka, where data plane agents submit endpoints to a central distribution system for global visibility.                 |
|  21 | IP addressing uses provider subnets in the cloud and BGP advertisement on-prem, currently utilizing a custom SL7 block sufficient for foreseeable scale.                |

# Video

[![Video thumbnail](https://img.youtube.com/vi/0msHPHXJF1s/hqdefault.jpg)](https://www.youtube.com/watch?v=0msHPHXJF1s)

[Watch on YouTube](https://www.youtube.com/watch?v=0msHPHXJF1s)
