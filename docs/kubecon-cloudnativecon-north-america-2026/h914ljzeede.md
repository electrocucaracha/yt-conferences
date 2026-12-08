---
layout: default
title: "Autoscaling Reality Check: The Hands-On HTTP Optimization Challenge - David Pech, Wrike"
nav_order: 179
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "David Pek, a software engineer from the Czech Republic, presents a hands-on session on Kubernetes pod-level autoscaling, emphasizing that real-world enterprise applications face complex startup del..."
resource: "https://www.youtube.com/watch?v=h914LjZEeDE"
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

David Pek, a software engineer from the Czech Republic, presents a hands-on session on Kubernetes pod-level autoscaling, emphasizing that real-world enterprise applications face complex startup delays, sidecar dependencies, and mixed workloads that contradict the "easy" narrative often seen in vendor demos.
Using a GitOps-managed environment with Argo CD, Knative, and K6 load testing, he guides the audience through six practical scenarios, ranging from simple Nginx CPU-based scaling to complex microservice chains with BFF patterns.
The session highlights critical pitfalls such as the inefficiency of CPU-based scaling for I/O-bound tasks, the impact of slow Java startup times on reaction speed, and the dangers of scaling to zero, which can cause metric loss and cold-start anomalies.
By analyzing detailed Grafana dashboards, Pek demonstrates how to identify bottlenecks, such as PHP worker limits causing request timeouts or misaligned concurrency settings in Knative, and shows how tuning parameters like panic windows and replica minimums can significantly improve latency and availability.
The core takeaway is that effective autoscaling requires deep understanding of application-specific metrics, careful alignment of infrastructure threads with application workers, and a strategic approach to balancing cost efficiency against the risk of service degradation during traffic spikes.

# Main Points

|   # | Main point                                                                                                                                                                                                  |
| --: | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | The session focuses on practical pod-level autoscaling challenges, moving beyond simple vendor demos to address real-world complexities like slow application startup and mixed workloads.                  |
|   2 | Real-world applications often require minutes to start up, unlike the seconds seen in demos, which significantly impacts autoscaling reaction times and readiness probes.                                   |
|   3 | Autoscaling is not just about scaling up; scaling down efficiently after peak hours is a distinct and often harder discipline that requires careful tuning to avoid resource waste.                         |
|   4 | The hands-on lab uses K3D, Kubernetes, Argo CD, Knative, and K6 for load testing, with a recommendation to use GitHub Codespaces for better network reliability than conference Wi-Fi.                      |
|   5 | Six specific scenarios are covered, ranging from simple Nginx static pages to complex BFF patterns involving chained microservices and scale-to-zero behaviors.                                             |
|   6 | Benchmarking involves up to 50 parallel requests with a 5-second client timeout, measuring availability, latency percentiles (P50, P90, P99), and resource efficiency.                                      |
|   7 | In the Nginx CPU scaling round, default configurations often underperform due to limited worker processes and CPU throttling, requiring right-sizing and thread alignment for optimal throughput.           |
|   8 | Knative introduces container concurrency limits and a queueing mechanism, but default settings include a 70% overprovisioning Slack, leading to more pods than strictly necessary for the load.             |
|   9 | Adjusting Knative's measurement window from 60 seconds to 20 seconds allows for faster scale-down reactions but introduces volatility and unpredictable behavior in scaling decisions.                      |
|  10 | Combining Nginx and PHP-FPM in a single pod creates bottlenecks when PHP workers are limited, causing request queuing and eventual client timeouts if the system becomes congested.                         |
|  11 | Metrics collection itself can impact performance, as scraping PHP-FPM status can occupy a worker, creating a baseline load that must be accounted for in capacity planning.                                 |
|  12 | Java applications present significant challenges due to long startup times (30-50 seconds) and high initial CPU usage for JVM loading, making rapid autoscaling difficult without pre-warming or GraalVM.   |
|  13 | Scaling to zero results in a cold start where initial requests are slow and metrics are unavailable, often causing Knative to overprovision pods during the panic window due to perceived high demand.      |
|  14 | In BFF patterns with chained microservices, independent autoscaling of each service can lead to complex latency issues and different HTTP error codes (e.g., 504 vs 502) depending on where timeouts occur. |
|  15 | CPU is generally a poor scaling metric for I/O-bound or mixed workloads; metrics should align with the specific bottleneck, such as concurrent requests, IOPS, or memory usage.                             |
|  16 | Effective autoscaling requires understanding the end-to-end user experience rather than just internal microservice metrics, as internal latencies may not reflect the final response time.                  |
|  17 | The session emphasizes that there is no one-size-fits-all solution; teams must identify their specific bottlenecks and align scaling strategies with business risk tolerance and workload characteristics.  |

# Video

[![Video thumbnail](https://img.youtube.com/vi/h914LjZEeDE/hqdefault.jpg)](https://www.youtube.com/watch?v=h914LjZEeDE)

[Watch on YouTube](https://www.youtube.com/watch?v=h914LjZEeDE)
