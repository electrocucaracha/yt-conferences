---
layout: default
title: "Will Your Gateway Leave You High and Dry? - John Howard, Solo.io & Mitch Connors, Microsoft"
nav_order: 232
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "John Howard and Mitch Connors present the results of the Gateway API Bench V3, a comprehensive benchmarking project designed to evaluate the production readiness of six Kubernetes gateway implement..."
resource: "https://www.youtube.com/watch?v=GLlbQqKUyu4"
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

John Howard and Mitch Connors present the results of the Gateway API Bench V3, a comprehensive benchmarking project designed to evaluate the production readiness of six Kubernetes gateway implementations: Agent Gateway, Envoy Gateway, Istio, K Gateway, NGINX Gateway, and Traefik.
The speakers emphasize that while the Gateway API provides a standardized interface to avoid vendor lock-in, significant performance and reliability differences exist among providers, particularly regarding resource consumption, configuration propagation speed, and multi-tenancy isolation.
Key findings include that Traefik’s monolithic architecture violates multi-tenancy guarantees by leaking routes across namespaces, while the NGINX Gateway exhibited a critical deadlock issue requiring manual restarts and consumed significantly more CPU than its counterparts.
Additionally, the analysis revealed that Envoy-based gateways like Istio, K Gateway, and Envoy Gateway retain memory after route deletion and expose a high volume of default metrics, which can lead to substantial operational costs if not customized.
Despite these specific issues, the overall industry trend shows marked improvement in stability and performance compared to previous benchmarks, with most gateways successfully handling zero-downtime rollouts and high-scale route updates, though the presenters advise users to run reproducible tests tailored to their specific workloads to make informed decisions.

# Main Points

|   # | Main point                                                                                                                                     |
| --: | ---------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | The presentation focuses on Gateway API implementations rather than AI, covering networking, gateways, and Kubernetes.                         |
|   2 | Gateway API provides a standardized way to route traffic, reducing vendor lock-in compared to the deprecated Ingress NGINX.                    |
|   3 | Six gateway providers were tested: Agent Gateway, Envoy Gateway, Istio, K Gateway, NGINX Gateway, and Traefik.                                 |
|   4 | The Gateway API Bench project evaluates gateways on production reliability, scale, and edge cases rather than just throughput.                 |
|   5 | The benchmark results are reproducible, with data shared to minimize bias despite the presenters' affiliations with the projects.              |
|   6 | A simple route update test showed that Envoy Gateway and NGINX experienced brief downtime, while others maintained 200 responses.              |
|   7 | Traefik uses a joined architecture that violates Gateway API multi-tenancy guarantees by applying routes across namespaces.                    |
|   8 | In a 5,000-route scale test, NGINX consumed significantly more CPU on the data plane compared to Envoy-based gateways.                         |
|   9 | Envoy Gateway and K Gateway exposed approximately 350,000 metrics by default, leading to higher resource usage and potential costs.            |
|  10 | NGINX experienced deadlocks in about 30% of tests, requiring manual restarts to recover from configuration processing stops.                   |
|  11 | Route application latency was generally under one second for most implementations, with Traefik showing a two-second floor.                    |
|  12 | Rolling restarts of backends resulted in zero downtime across all tested gateways, indicating strong reliability.                              |
|  13 | NGINX and Traefik encountered errors during gateway rollouts, while other implementations performed well.                                      |
|  14 | Throughput tests showed all gateways capable of handling high concurrent connections, with NGINX differing due to default keep-alive settings. |
|  15 | Feature conformance varies, with some providers choosing not to implement specific Gateway API features despite meeting conformance tests.     |
|  16 | The industry has improved significantly over the past year, with fewer critical failures and better resource management in recent versions.    |
|  17 | Agent Gateway, written in Rust, demonstrates lower resource consumption due to its purpose-built, lean design compared to Envoy.               |
|  18 | The benchmark encourages users to run reproducible tests tailored to their specific environments for accurate performance insights.            |

# Video

[![Video thumbnail](https://img.youtube.com/vi/GLlbQqKUyu4/hqdefault.jpg)](https://www.youtube.com/watch?v=GLlbQqKUyu4)

[Watch on YouTube](https://www.youtube.com/watch?v=GLlbQqKUyu4)
