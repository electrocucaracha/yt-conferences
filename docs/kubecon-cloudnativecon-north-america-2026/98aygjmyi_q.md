---
layout: default
title: "Unblocking Istio: Living Traffic Management Live! - Oscar Castillo, Genius Sports"
nav_order: 24
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "The presenter demonstrates several traffic management scenarios using Istio, beginning with canary releases that allow for weighted traffic distribution, such as sending 30% or 80% of requests to a..."
resource: "https://www.youtube.com/watch?v=98AYGJMyI_Q"
youtube_stats:
  view_count: 41
  like_count: 1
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

The presenter demonstrates several traffic management scenarios using Istio, beginning with canary releases that allow for weighted traffic distribution, such as sending 30% or 80% of requests to a new application version while the remainder goes to the stable version.
The demonstration also covers blue-green deployment, where all traffic is directed to a new version for testing before being promoted, and header-based routing, which splits traffic based on specific header values like A, B, or C.
Additionally, the speaker explains traffic mirroring, a feature that replicates production traffic to a secondary target to test new versions without impacting live users.
Finally, the presentation highlights fault injection, a capability that simulates network issues such as delays and errors to help developers understand how applications handle failures and to improve observability and architectural design.

# Main Points

|   # | Main point                                                                                                                           |
| --: | ------------------------------------------------------------------------------------------------------------------------------------ |
|   1 | Istio supports canary deployments by configuring traffic weights to split requests between application versions.                     |
|   2 | A 30% traffic weight configuration directs approximately 30 requests to version two and 70 to version one out of 100 total requests. |
|   3 | Adjusting the weight to 80% results in version two receiving 80 requests and version one receiving the remaining 20.                 |
|   4 | Blue-green deployment allows sending all traffic to a new version for testing before promoting it.                                   |
|   5 | In blue-green scenarios, traffic can be shifted entirely to version two to validate the new application.                             |
|   6 | Promoting a different version involves changing the weight configuration to redirect all traffic to the desired target.              |
|   7 | Header-based routing enables traffic distribution based on specific header values such as A, B, and C.                               |
|   8 | Sending 100 requests with header-based rules splits the traffic across the defined header categories.                                |
|   9 | Traffic mirroring replicates production traffic to a secondary target without affecting the primary response.                        |
|  10 | Mirroring is useful for testing new versions using live production traffic data.                                                     |
|  11 | Fault injection is an Istio feature that emulates networking problems for testing purposes.                                          |
|  12 | Fault injection can simulate specific error rates, such as 20% errors, and introduce delays like one second.                         |
|  13 | This feature supports chaos engineering to understand how applications handle errors and network issues.                             |
|  14 | Fault injection helps verify observability, fix application bugs, and design robust architectures.                                   |

# Video

[![Video thumbnail](https://img.youtube.com/vi/98AYGJMyI_Q/hqdefault.jpg)](https://www.youtube.com/watch?v=98AYGJMyI_Q)

[Watch on YouTube](https://www.youtube.com/watch?v=98AYGJMyI_Q)
