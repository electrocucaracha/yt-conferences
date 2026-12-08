---
layout: default
title: "Linkerd, The Service Mesh for Everyone: gRPC Load Balancing & More - Joe Fuller, Buoyant"
nav_order: 135
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Linkerd 2.20 introduces significant enhancements to service mesh capabilities, focusing on optimized gRPC load balancing and improved resource efficiency."
resource: "https://www.youtube.com/watch?v=LHt9SofedVE"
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

Linkerd 2.20 introduces significant enhancements to service mesh capabilities, focusing on optimized gRPC load balancing and improved resource efficiency.
The release features rate-limit-aware load balancing, which penalizes endpoints returning 429 or "resource exhausted" responses to prevent traffic from piling onto overloaded pods, alongside a new unified circuit breaking mode that ejects failing endpoints based on success rates and consecutive failures.
Benchmarking data demonstrates that Linkerd’s default per-request load balancing significantly outperforms connection-based approaches, maintaining high throughput and low tail latency even when individual pods are slowed or failing.
Additionally, the update reduces control plane memory usage by up to 84% through optimized destination controller snapshots and makes native sidecars generally available and enabled by default, ensuring proper startup and shutdown ordering for applications.
These features, along with improved inbound metrics and OpenTelemetry support, are designed to provide a more resilient and efficient mesh experience, with further improvements such as a new Go-based CNI controller and expanded Kubernetes support planned for the upcoming 2.21 release.

# Main Points

|   # | Main point                                                                                                                                                   |
| --: | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
|   1 | Linkerd is a CNCF graduated service mesh with 10 years in production, offering mTLS, per-request load balancing, and golden metrics.                         |
|   2 | The project uses a purpose-built Rust micro-proxy that is small, fast, and memory-safe.                                                                      |
|   3 | GRPC load balancing on Kubernetes is challenging because HTTP/2 multiplexing often leads to sticky sessions where new pods do not receive traffic.           |
|   4 | Linkerd performs layer seven load balancing using a power of two choices algorithm to distribute requests across all healthy endpoints.                      |
|   5 | Benchmarks show Linkerd achieves 92% of no-mesh throughput, significantly outperforming Envoy-based meshes which achieve 41-55%.                             |
|   6 | Linkerd’s latency-aware balancing routes around slow pods, maintaining low P99 latency even when one pod is significantly slower.                            |
|   7 | Version 2.20 introduces rate limit-aware load balancing to prevent traffic from being sent to pods rejecting requests with 429 or resource exhausted errors. |
|   8 | This feature applies a penalty to overloaded endpoints, causing them to lose traffic until they recover, with penalties decaying over time.                  |
|   9 | Circuit breaking in 2.20 adds a unified failure accrual mode that ejects endpoints based on success rate or consecutive failures.                            |
|  10 | Ejected endpoints are probed with real requests and re-admitted upon success, with backoff times doubling up to one minute.                                  |
|  11 | The destination controller in 2.20 reduces control plane memory usage by up to 84% by sharing endpoint snapshots among proxies.                              |
|  12 | Native sidecars are now generally available and enabled by default, ensuring the proxy is ready before the application starts.                               |
|  13 | Inbound metrics have been improved to match outbound capabilities, including requests, statuses, and durations.                                              |
|  14 | Future releases include a Go-based CNI controller, support for Kubernetes 1.36 and 1.37, and fixes for gRPC web clients.                                     |
|  15 | A breaking change in upcoming versions blocks requests to ports not defined on the service, even if a service profile exists.                                |
|  16 | Deprecated alpha and beta native sidecar annotations will be removed in the next major release.                                                              |
|  17 | Community discussions are ongoing regarding session affinity, outbound default proxy for plaintext refusal, and proxy protocol V2 support.                   |
|  18 | Users are advised to test new alpha features in lower environments before production rollout and to migrate away from deprecated service profiles.           |

# Video

[![Video thumbnail](https://img.youtube.com/vi/LHt9SofedVE/hqdefault.jpg)](https://www.youtube.com/watch?v=LHt9SofedVE)

[Watch on YouTube](https://www.youtube.com/watch?v=LHt9SofedVE)
