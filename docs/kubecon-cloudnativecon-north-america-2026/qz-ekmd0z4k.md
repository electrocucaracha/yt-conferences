---
layout: default
title: "Your Routes, My Rules: Making Gateway API Work at Enterprise Scale - David Jumani, Solo.io"
nav_order: 316
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "David Jumani, a maintainer of K Gateway and team leader at solo.io, explains how the Envoy-based API gateway addresses enterprise-scale challenges beyond simple request throughput."
resource: "https://www.youtube.com/watch?v=Qz-EkMd0z4k"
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

David Jumani, a maintainer of K Gateway and team leader at solo.io, explains how the Envoy-based API gateway addresses enterprise-scale challenges beyond simple request throughput.
He highlights the difficulty of managing dozens of teams and the limitations of standard reference grants in preventing route conflicts, proposing K Gateway’s route delegation feature as a solution where platform teams define parent routes with policies that child routes inherit or selectively override.
This approach ensures integrated policy management and utilizes Envoy strict validation to reject misconfigurations rather than crashing the entire gateway.
Built on Istio’s KRT declarative runtime, the system optimizes performance by sharing base configurations and only shipping necessary changes, supporting massive scales such as 700,000 concurrent gRPC streams and 300,000 churning pods.
Additionally, the latest 2.5 release significantly reduces CPU and memory usage, and K Gateway extends routing capabilities beyond the local cluster to external services like AWS Lambda and Google Cloud.

# Main Points

|   # | Main point                                                                                                                                                           |
| --: | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | K Gateway is an API gateway implementation based on Envoy that has existed since 2018 and was recently contributed to the CNCF.                                      |
|   2 | Enterprise scale challenges often involve managing dozens of teams and preventing configuration conflicts rather than just handling high request per second volumes. |
|   3 | Standard Gateway API reference grants define route connections but cannot enforce specific prefixes or prevent one route from overriding another.                    |
|   4 | K Gateway introduces route delegation, allowing a parent route with a defined prefix to delegate to sub-routes managed by specific teams.                            |
|   5 | In route delegation, the platform team creates the parent route, and child routes inherit the hostname and path structure while routing to specific backends.        |
|   6 | Integrated policies allow the platform team to define policies on the parent route that children can inherit or selectively override if trusted.                     |
|   7 | Envoy strict validation rejects misconfigured routes to prevent the entire gateway from being brought down during rollouts.                                          |
|   8 | The system is built upon KRT, Istio's declarative runtime, which triggers recomputation only when changes occur to optimize performance.                             |
|   9 | Proxies share a base configuration that is tweaked for specific requirements like zone awareness, and only necessary updates are shipped to reduce churn impact.     |
|  10 | K Gateway supports massive scale, with users handling 700,000 concurrent gRPC streams per second, 90,000 validations per second, and over 200 proxies.               |
|  11 | High-churn environments with 300,000 pods churning 11 times a day are supported without sending unnecessary updates to churning pods.                                |
|  12 | The 2.5 release reduced CPU utilization by 70% at a scale of 5,000 routes and memory by 95% with 40,000 routes.                                                      |
|  13 | Proxy memory usage was reduced by 48% in the latest release to further optimize resource consumption.                                                                |
|  14 | Routes can extend beyond the local cluster to external services such as AWS, Lambdas, Google Cloud, and Istio meshes.                                                |
|  15 | The solution enables teams to move fast while platform teams maintain control through delegation, policy inheritance, and external routing capabilities.             |

# Video

[![Video thumbnail](https://img.youtube.com/vi/Qz-EkMd0z4k/hqdefault.jpg)](https://www.youtube.com/watch?v=Qz-EkMd0z4k)

[Watch on YouTube](https://www.youtube.com/watch?v=Qz-EkMd0z4k)
