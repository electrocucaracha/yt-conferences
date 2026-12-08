---
layout: default
title: "Istio at Scale: Lessons, Pitfalls, and Observability - Adarsh  Kumar"
nav_order: 85
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "The speaker presents a debugging case study involving Istio in a production environment, where unexpected CPU spikes in sidecar containers triggered HPA alerts despite stable application traffic."
resource: "https://www.youtube.com/watch?v=RN6_txfibNk"
youtube_stats:
  view_count: 0
  like_count: 8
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

The speaker presents a debugging case study involving Istio in a production environment, where unexpected CPU spikes in sidecar containers triggered HPA alerts despite stable application traffic.
Investigation revealed that frequent XDS pushes were caused by constant churn in a "noisy" namespace containing spot or preemptible VMs, which forced the sidecars to continuously update their cluster configurations.
To resolve this, the team utilized Istio’s `Sidecar` resource to restrict service discovery, limiting the sidecars to only observe workloads within their own namespace and ignoring the noisy external services.
This configuration change successfully eliminated the CPU spikes and significantly reduced memory usage across the mesh.
The primary takeaway emphasized is the importance of thoroughly reading the Istio documentation and properly configuring service visibility before deployment to prevent such performance issues.

# Main Points

|   # | Main point                                                                                                                                                       |
| --: | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | The primary goal is to demonstrate how to approach debugging specific Istio production issues.                                                                   |
|   2 | In the Istio sidecar model, a control plane component configures a data plane component, typically Envoy, which acts as the sidecar.                             |
|   3 | Service meshes provide traffic management, observability, and other features to the system.                                                                      |
|   4 | Sidecar injection is triggered by an admission webhook when a pod is created, adding both a sidecar container and an init container for traffic capture.         |
|   5 | Injection locations are determined by adding the Istio injection enabled label at the namespace or workload level.                                               |
|   6 | Request tracing in Envoy involves listeners for traffic entry, routes for URI matching, clusters for endpoint groups, and endpoints for the actual applications. |
|   7 | The team encountered HPA max-out alerts without a corresponding increase in application traffic.                                                                 |
|   8 | Prometheus metrics revealed a spiky pattern in sidecar container CPU usage that repeatedly maxed out and then recovered.                                         |
|   9 | Telemetry analysis showed a high volume of XDS pushes, but the root cause was initially unclear as no microservices had changed.                                 |
|  10 | Istiod uses informers to listen to Kubernetes changes, creating a queue to push configuration updates to sidecars.                                               |
|  11 | The root cause was identified as constant churn from spot or preemptible VMs causing pod rescheduling and IP changes.                                            |
|  12 | These changes triggered continuous EDS pushes, leading to CPU spikes during configuration preparation and pushing.                                               |
|  13 | The solution involved restricting the scope of what the sidecar proxy knows about other workloads.                                                               |
|  14 | Three options exist for restriction: sidecar import, export, and the mesh-wide discovery selector.                                                               |
|  15 | The team used the sidecar import option to limit visibility to workloads only within the same namespace.                                                         |
|  16 | After applying the restriction, unrelated clusters such as noisy workers, Prometheus, and Grafana were removed from the proxy configuration.                     |
|  17 | This change eliminated the CPU spikes caused by unnecessary configuration updates.                                                                               |
|  18 | Memory usage on individual sidecars was substantially reduced due to the smaller configuration size.                                                             |
|  19 | The environment contained over 150 microservices and thousands of pods, making the optimization significant.                                                     |
|  20 | The key takeaway is to read the Istio documentation thoroughly before rolling out changes to avoid such issues.                                                  |

# Video

[![Video thumbnail](https://img.youtube.com/vi/RN6_txfibNk/hqdefault.jpg)](https://www.youtube.com/watch?v=RN6_txfibNk)

[Watch on YouTube](https://www.youtube.com/watch?v=RN6_txfibNk)
