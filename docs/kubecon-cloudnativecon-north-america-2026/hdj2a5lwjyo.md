---
layout: default
title: Keeping Envoy Boring in an eBPF Datapath (Cilium L7)
nav_order: 215
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Katerina from Isovalent explains how Envoy integrates with Cilium’s eBPF data path to enforce L3, L4, and L7 network policies in Kubernetes."
resource: "https://www.youtube.com/watch?v=Hdj2a5LwJYo"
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

Katerina from Isovalent explains how Envoy integrates with Cilium’s eBPF data path to enforce L3, L4, and L7 network policies in Kubernetes.
The Cilium agent programs the eBPF data path for basic connectivity checks and, when HTTP inspection is enabled, configures a node-local Envoy instance to handle advanced HTTP policy enforcement.
A single Cilium Network Policy is translated into two distinct configurations: a data path redirect for lower-layer checks and an Envoy rule for L7 inspection, ensuring that traffic is only redirected to Envoy once the policy is ready to avoid dependency issues.
To maintain reliability, the system uses a custom Cilium proxy build with minimal extensions, retains the last accepted configuration upon update failures or agent restarts, and employs Hubble for observability of policy verdicts.
Ongoing efforts focus on improving performance and stability by migrating from a legacy split XDS mode to a Go control plane-based EDS implementation and developing NPRDS to split large policy updates into smaller, granular resources.

# Main Points

|   # | Main point                                                                                                                                                                                              |
| --: | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | Cilium is a Kubernetes CNI that uses eBPF for connectivity and L3/L4 security, while Envoy handles L7 HTTP inspection when enabled.                                                                     |
|   2 | The Cilium agent programs the eBPF data path for identity, protocol, and port checks, and configures a node-local Envoy instance for HTTP policy enforcement.                                           |
|   3 | A single Cilium Network Policy object is translated into two distinct configurations: a data path redirect for L3/L4 checks and an Envoy HTTP rule for L7 checks.                                       |
|   4 | The data path enforces lower-layer denials by dropping traffic if identity or port checks fail, resulting in no HTTP response to the client.                                                            |
|   5 | Envoy enforces higher-layer policies by parsing HTTP requests and returning a 403 status code if the method or path violates the configured rules.                                                      |
|   6 | The Cilium agent ensures synchronization between the data path and Envoy, preventing traffic from relying on HTTP rules before Envoy is ready to enforce them.                                          |
|   7 | Envoy integration utilizes specific features including the HTTP connection manager, custom Cilium filters for identity-based decisions, and original destination extensions for transparent forwarding. |
|   8 | Hubble, Cilium's observability tool, records L7 policy verdicts separately from HTTP response codes to provide detailed visibility into request handling.                                               |
|   9 | Advanced policies include DNS rules via the Cilium DNS proxy and SNI rules for TLS handshakes, though full HTTP inspection within TLS requires trusted certificate termination.                         |
|  10 | Reliability is maintained by shipping a custom Cilium proxy build with a minimal set of extensions and a compatibility matrix linking specific Cilium and Envoy versions.                               |
|  11 | The system retains the last accepted configuration if Envoy rejects a new update (NACK) or if the Cilium agent restarts, preventing unnecessary traffic interruptions.                                  |
|  12 | Ongoing work involves migrating from a legacy split XDS mode to a Go control plane-based EDS implementation to improve performance and stability.                                                       |
|  13 | The development of NPRDS (Network Policy Resource Discovery Service) aims to split large policy objects into smaller resources like endpoints and selectors to reduce update overhead.                  |
|  14 | Delta XDS and NPRDS work together to optimize performance by reusing streams and sending only changed data, avoiding the need to rebuild and deliver large policy updates for minor changes.            |

# Video

[![Video thumbnail](https://img.youtube.com/vi/Hdj2a5LwJYo/hqdefault.jpg)](https://www.youtube.com/watch?v=Hdj2a5LwJYo)

[Watch on YouTube](https://www.youtube.com/watch?v=Hdj2a5LwJYo)
