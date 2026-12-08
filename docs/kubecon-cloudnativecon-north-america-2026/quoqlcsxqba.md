---
layout: default
title: "How Anthropic Almost Melted GKE (And the PRs... Maciek Różacki, Google & Jian Cheung, Anthropic"
nav_order: 114
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: 'Jen from Anthropic and Maciek Rozadzki from Google share six "war stories" detailing how their teams stabilized some of the world’s largest Kubernetes clusters by addressing bottlenecks that arise ...'
resource: "https://www.youtube.com/watch?v=QuoQlCSXQbA"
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

Jen from Anthropic and Maciek Rozadzki from Google share six "war stories" detailing how their teams stabilized some of the world’s largest Kubernetes clusters by addressing bottlenecks that arise from high pod churn and control plane load.
They debunk the myths that AI clusters are static and that etcd is the primary failure point, explaining that the real challenges lie in the API server, controller manager, and node agents when operating at massive scale.
The first story describes how mispriced list requests in the API Priority and Fairness (APF) system caused a memory spike and a cascading failure loop, which was fixed by adjusting watch cache windows and implementing honest pricing for list operations.
The second incident involved a single API server replica with a stale watch cache forcing full storage scans for consistent reads, leading to high latency; this was resolved by optimizing client requests to use resource versions and adding server-side protections to prevent falling back to storage scans.
The third story highlights a CPU inefficiency in the DaemonSet controller, where redundant parsing of tolerations and affinity for every node caused significant garbage collection pauses, fixed by parsing these fields once per sync to reduce time per sync by 97%.
The fourth issue stemmed from the EndpointSlice controller checking every service for each pod update, causing lag in DNS and other controllers, which was mitigated by moving work to a queue and isolating hot controllers to shrink the blast radius.
The fifth bug involved the StatefulSet controller treating a 404 error during pod deletion as a fatal error, causing it to abort and requeue indefinitely, which was fixed by treating 404s as successful deletions to allow the scaling process to continue.
Finally, the sixth story details a restart storm triggered by a control plane upgrade where CNI agents failed to start within their probe timeouts due to high cluster load, creating a livelock; the team resolved this by implementing staggered recovery, blocking node traffic to let the control plane recover, and then admitting nodes in waves to prevent simultaneous reconnection storms.
These incidents led to upstream Kubernetes improvements, including better cost estimation, cache optimizations, and a new feature to park slow watchers rather than killing them, emphasizing that effective large-scale operations require isolating blast radii and ensuring recovery mechanisms are designed for high-load scenarios.

# Main Points

|   # | Main point                                                                                                                                        |
| --: | ------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | AI clusters are not static; constant pod churn and CPU auto-scaling create continuous load on the control plane.                                  |
|   2 | Etcd is rarely the bottleneck at scale; bottlenecks typically shift to the API server, controller manager, and node agents.                       |
|   3 | API server overload protection mispriced large list requests, causing memory spikes, replica crashes, and a cascading failure loop.               |
|   4 | Fixes included sizing the watch cache window to request timeouts and charging lists by response size in Kubernetes 1.33 and 1.34.                 |
|   5 | A node add-on requesting consistent reads without a resource version forced full storage scans when the watch cache lagged.                       |
|   6 | Graphing individual API server replicas revealed one replica causing high latency due to storage scans.                                           |
|   7 | Fixes involved using resource version zero for watch-based reads and returning 429 errors instead of falling through to storage scans.            |
|   8 | The daemon set controller performed redundant work by parsing tolerations and affinity for every node on every sync.                              |
|   9 | Optimizing this loop reduced time per sync by 97% and memory allocations by over 99% in Kubernetes 1.37.                                          |
|  10 | Endpoint slice controllers checked pods against every service in a namespace, causing lag in shared informers and DNS.                            |
|  11 | Fixes included moving per-pod work to queues and isolating hot controllers to prevent blocking other processes.                                   |
|  12 | StatefulSet controllers treated 404 errors on pod deletion as failures, aborting syncs and blocking remaining pods.                               |
|  13 | Treating 404s as successful deletions in Kubernetes 1.36 resolved the issue where phantom pods blocked scaling.                                   |
|  14 | A restart storm occurred when repair automation recreated all control plane VMs simultaneously, breaking watches and overwhelming the API server. |
|  15 | CNI agents failed startup probes because their initialization time exceeded the kubelet's probe budget, creating a livelock.                      |
|  16 | Recovery required staggering node reconnection via firewall rules to prevent simultaneous API server overload.                                    |
|  17 | Kubernetes 1.35 introduced staggered repair for control plane VMs and improved leader election for VPA recommenders.                              |
|  18 | New features allow parking slow watchers instead of killing them, preventing 410 errors and forced re-lists.                                      |
|  19 | Operating at scale requires managing carried patches that must eventually be upstreamed to avoid reapplication on upgrades.                       |
|  20 | The true limit of Kubernetes clusters is often the blast radius times recovery time, not just node count.                                         |
|  21 | Innovation is shifting toward add-ons and plugin architectures that allow customization without forking the core project.                         |

# Video

[![Video thumbnail](https://img.youtube.com/vi/QuoQlCSXQbA/hqdefault.jpg)](https://www.youtube.com/watch?v=QuoQlCSXQbA)

[Watch on YouTube](https://www.youtube.com/watch?v=QuoQlCSXQbA)
