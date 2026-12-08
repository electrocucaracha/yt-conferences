---
layout: default
title: "SIG API Machinery in the Era of AI: Updates - Joe Betz, Google"
nav_order: 36
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Joe Betts, a Tech Lead for SIG API Machinery at Google, presented an update on the Kubernetes SIG’s recent progress, highlighting a 50% increase in pull requests and significant improvements in sca..."
resource: "https://www.youtube.com/watch?v=DSrE4vv8iZo"
youtube_stats:
  view_count: 0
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

Joe Betts, a Tech Lead for SIG API Machinery at Google, presented an update on the Kubernetes SIG’s recent progress, highlighting a 50% increase in pull requests and significant improvements in scale and efficiency, including a 63% boost in write throughput and a 2.7x reduction in storage size via object compression.
The talk detailed enhancements in resilience and graceful degradation, such as the implementation of the storage version migrator, mix version proxy, and stale controller protection, which ensure smoother upgrades and controller leadership handoffs.
In terms of code organization and development, the SIG deprecated GoGo Protobuf, optimized internal type conversions to reduce memory allocations, and introduced declarative validation tags that eliminate over 60% of manual validation code and associated review friction.
Additionally, the presentation covered advancements in controller infrastructure, including safe read-your-writes mechanisms and significant updates to the Python client for AI workloads, while outlining future goals such as improving CRD storage efficiency, making scale testing more self-service, and expanding declarative API features.
Betts concluded by encouraging community participation through code reviews, attending SIG meetings, and testing alpha features to provide early feedback, emphasizing the importance of maintaining a robust and efficient API infrastructure for the broader Kubernetes ecosystem.

# Main Points

|   # | Main point                                                                                                                                                                |
| --: | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | SIG API Machinery is responsible for Kubernetes API infrastructure, extensibility mechanisms like CRDs and admission control, and client-side controller frameworks.      |
|   2 | The SIG experienced a 50% increase in pull requests and continued growth in contributors, placing higher load on reviewers.                                               |
|   3 | A 63% improvement in overall write throughput was achieved through coordinated efforts to optimize the API server.                                                        |
|   4 | Storage object compression is in alpha, showing a 2.7x decrease in storage size, while opting out of managed fields offers up to a 55% decrease in traffic.               |
|   5 | Cache performance was improved by switching to streaming operations between the API server and etcd, resulting in a more leveled memory utilization curve.                |
|   6 | The storage version migrator has landed, allowing users to convert stored CRD versions and eventually remove conversion webhooks.                                         |
|   7 | Mix version proxy provides a single pane of glass during upgrades by proxying requests to the appropriate API server version.                                             |
|   8 | Stale controller protection prevents controllers from reconciling against outdated state, and graceful leader handoff minimizes unavailability during leadership changes. |
|   9 | Undecryptable cleanup allows for the removal of encrypted data when keys are lost or data needs to be purged.                                                             |
|  10 | Controller leader election is being improved to allow controllers to survive control plane outages by keeping caches warm and reconnecting smoothly.                      |
|  11 | Model-based correctness testing has been introduced, identifying and fixing several issues, alongside general improvements to watch cache resilience.                     |
|  12 | GoGo Protobuf has been deprecated in the runtime stack, simplifying the codebase to use a single Protobuf implementation.                                                 |
|  13 | Two new modules were introduced to clean up the dependency tree, allowing clients to pull in API extensions without server-side code.                                     |
|  14 | Internal types are being aligned with preferred serving types to eliminate needless copies and reduce memory allocations during conversion.                               |
|  15 | JSON v2 is being adopted for better performance, particularly for CRDs, and the Quantity type has been stabilized for correctness and performance.                        |
|  16 | Declarative validation using tags replaces handwritten validation, eliminating over 60% of API review comments related to validation mechanics.                           |
|  17 | A new linter checks for API definition errors based on validation tags, and a command-line tool detects backwards-incompatible CRD changes.                               |
|  18 | Mutating admission policy is now stable, and manifest-based admission config allows cluster administrators to lock in admission policies at startup.                      |
|  19 | Controller runtime features include a safe read-your-writes mechanism and improvements to queuing and subresource patching.                                               |
|  20 | The Python client has seen significant development, including typed models, async I/O, and full informers to support AI stacks.                                           |
|  21 | Future work includes improving CRD storage efficiency, making scale testing more self-served, and increasing configurability of watch cache memory.                       |
|  22 | Efforts are underway to bring resilience across API server restarts, stall and resume, and mix version proxy to GA.                                                       |
|  23 | Declarative semantics for feature-gated fields and better exposure of validation rules to users are planned for future releases.                                          |
|  24 | Contributors are encouraged to try alpha features, use new linters, and participate in SIG meetings to provide early feedback.                                            |

# Video

[![Video thumbnail](https://img.youtube.com/vi/DSrE4vv8iZo/hqdefault.jpg)](https://www.youtube.com/watch?v=DSrE4vv8iZo)

[Watch on YouTube](https://www.youtube.com/watch?v=DSrE4vv8iZo)
