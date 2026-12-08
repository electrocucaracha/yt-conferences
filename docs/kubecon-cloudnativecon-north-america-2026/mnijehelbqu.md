---
layout: default
title: "When Training Dies at 3 AM: Correlating Kubernetes Events... Wenjia Zhang & Yuchen Zhou, Google"
nav_order: 346
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "This presentation by Google engineering managers addresses the critical challenge of correlating Kubernetes infrastructure failures with AI framework errors, a common issue that leads to high mean ..."
resource: "https://www.youtube.com/watch?v=mnijEheLBqU"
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

This presentation by Google engineering managers addresses the critical challenge of correlating Kubernetes infrastructure failures with AI framework errors, a common issue that leads to high mean time to recovery and misdiagnosis in distributed training environments.
The speakers identify three primary obstacles: Kubernetes events lacking labels, the short-lived nature of events in etcd due to TTLs, and the fragmentation of context across different layers of the stack.
To solve this, they introduce a vendor-neutral, framework-agnostic architectural blueprint implemented in Ray and KubRay that performs an "in-flight join," capturing pod metadata and owner references before garbage collection occurs to establish a clear link between infrastructure events and specific AI jobs.
This solution includes a pluggable provider interface that ingests Kubernetes events into the Ray dashboard, allowing ML engineers to view infrastructure signals alongside application logs without needing direct access to Kubernetes command-line tools or additional agents.
Furthermore, the system bridges the gap for cluster-scoped hardware faults, such as GPU failures, by using the KubRay operator to forward node-level events into team-specific namespaces, ensuring that physical hardware issues are visible in the user’s dashboard.
The presentation concludes by highlighting that these patterns are fully open-sourced and applicable to other AI frameworks, providing a reusable methodology for improving observability and debugging efficiency across the entire AI infrastructure stack.

# Main Points

|   # | Main point                                                                                                                                              |
| --: | ------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | The presentation addresses the challenge of correlating Kubernetes infrastructure events with AI framework failures during distributed training.        |
|   2 | A common issue is hardware faults, such as GPU drops or volume timeouts, causing cascading failures that are misidentified as application errors.       |
|   3 | Kubernetes events suffer from short TTLs, ranging from five minutes to one hour, causing evidence to disappear before engineers can diagnose issues.    |
|   4 | Kubernetes events lack labels and owner references, making it difficult to correlate them with specific jobs or pods.                                   |
|   5 | Pod garbage collection removes metadata from etcd, preventing engineers from joining event data with pod information after a failure.                   |
|   6 | The solution involves an in-flight join strategy that captures pod and owner reference data before garbage collection occurs.                           |
|   7 | A pluggable platform event provider interface was introduced to make the system agnostic to specific infrastructure providers like Kubernetes or Slurm. |
|   8 | The Ray dashboard now includes a native platform event tab that displays infrastructure signals alongside application metrics.                          |
|   9 | The system uses a fixed-size buffer to store events and prevent memory leaks in the Ray head process.                                                   |
|  10 | Platform events are unified into the Ray event export pipeline, allowing them to be streamed to external logging systems like Cloud Logging or DataDog. |
|  11 | KubRay acts as a bridge to forward cluster-scoped node events, such as GPU faults, into the namespace of specific Ray clusters.                         |
|  12 | This approach avoids granting extra RBAC permissions to user pods by leveraging the KubRay operator's existing control plane permissions.               |
|  13 | Node events are deduplicated per Ray cluster to prevent noise from multiple worker pods on the same node.                                               |
|  14 | TPU observability is enhanced by integrating the Ray reporter agent with the TPU device plugin to expose live utilization metrics.                      |
|  15 | Dynamic Jaco and TPU profiling capabilities were added to the Ray dashboard for detailed performance analysis.                                          |
|  16 | The profiling data is visualized using the open-source TensorBoard X Profiler to identify compute or memory bandwidth bottlenecks.                      |
|  17 | The methodology emphasizes streaming infrastructure events with workload identifiers to survive etcd TTL limits.                                        |
|  18 | All features discussed, including TPU metrics and platform events, are open-sourced and merged upstream into Ray and KubRay.                            |

# Video

[![Video thumbnail](https://img.youtube.com/vi/mnijEheLBqU/hqdefault.jpg)](https://www.youtube.com/watch?v=mnijEheLBqU)

[Watch on YouTube](https://www.youtube.com/watch?v=mnijEheLBqU)
