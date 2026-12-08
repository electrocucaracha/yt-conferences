---
layout: default
title: "Not All Memory Is Equal: How To Properly... Braydon Kains, Google & Roger Coll, Grafana Labs"
nav_order: 227
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "This presentation by Braden and Roger, who work on OpenTelemetry’s system semantic conventions, addresses the complexity of accurately observing memory usage in Linux environments, particularly for..."
resource: "https://www.youtube.com/watch?v=Oridew7mWbw"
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

This presentation by Braden and Roger, who work on OpenTelemetry’s system semantic conventions, addresses the complexity of accurately observing memory usage in Linux environments, particularly for the OpenTelemetry Collector.
The speakers explain that different memory metrics, such as RSS, working set, and node memory usage, derive from distinct kernel files and calculation methods, leading to significant discrepancies between tools like `top` and Kubernetes cgroups.
They detail how Linux manages memory through virtual address spaces and page faults, highlighting that large binaries like the Collector contrib image load substantial amounts of file-backed code into RAM at startup, much of which may never be executed.
Through live demonstrations, they show how aggressive memory reclamation can cause performance degradation due to page thrashing, whereas soft reclamation based on working set metrics can safely reduce memory footprint without impacting throughput.
The talk concludes by recommending the collection of multiple metrics—specifically system memory usage, pod/container usage, working set, and RSS—to effectively manage costs, prevent OOM kills, and identify memory leaks, emphasizing that no single metric provides a complete picture of a process's memory behavior.

# Main Points

|   # | Main point                                                                                                                                                                                                     |
| --: | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | The OpenTelemetry Collector contrib binary exhibits high RSS memory usage at startup compared to the core binary due to loading extensive code and dependencies, even when using identical configurations.     |
|   2 | Memory metrics vary significantly depending on the source file read from the Linux filesystem, such as /proc/meminfo for host usage and /sys/fs/cgroup for node, pod, and container usage.                     |
|   3 | Host memory usage is calculated from the MemoryAvailable field in /proc/meminfo, while node memory usage is derived from cgroup files using anonymous and file-backed stats.                                   |
|   4 | Kubernetes uses the working set metric for eviction decisions, which excludes inactive file-backed pages, making it lower than total memory usage and more reflective of actual application needs.             |
|   5 | Linux manages memory using 4KB pages, distinguishing between anonymous pages for program data and file-backed pages for cached disk data to optimize performance and reclaimability.                           |
|   6 | The Go linker groups package functions together, causing the kernel to load entire 4KB pages containing unused functions, which contributes to high initial memory consumption in large binaries like contrib. |
|   7 | Under memory pressure, the kernel reclaims least recently used file-backed pages first; if insufficient space remains and dirty pages or anonymous pages dominate, an OOM kill occurs.                         |
|   8 | Aggressive memory reclamation can lead to page thrashing and increased refaults if active pages are evicted, whereas soft reclamation based on working set and pressure metrics minimizes performance impact.  |
|   9 | Recommended metrics for observability include system memory usage, pod or container memory usage for OOM prevention, working set for Kubernetes eviction logic, and RSS for identifying memory leaks.          |
|  10 | Implementing soft memory reclamation agents can significantly reduce memory footprint, such as saving 700MB of working set in a demo cluster, without affecting throughput or increasing memory pressure.      |
|  11 | The RSS metric represents the minimum memory required for a process to run, consisting of stack and heap allocations, and is critical for detecting memory leaks over time.                                    |
|  12 | There is no single universal memory metric; the appropriate choice depends on the specific context, such as cost optimization, resource planning, or preventing service disruptions.                           |

# Video

[![Video thumbnail](https://img.youtube.com/vi/Oridew7mWbw/hqdefault.jpg)](https://www.youtube.com/watch?v=Oridew7mWbw)

[Watch on YouTube](https://www.youtube.com/watch?v=Oridew7mWbw)
