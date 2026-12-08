---
layout: default
title: "Frameworkless ML Serving: Scaling to Thousands of... Robin Deaconu & Neb Jovanovic, Isomorphic Labs"
nav_order: 42
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Isomorphic Labs, a spin-off from Google DeepMind focused on AI-driven drug discovery, developed a bespoke, frameworkless machine learning serving platform to overcome the limitations of managed ser..."
resource: "https://www.youtube.com/watch?v=fAZ-8I62m5s"
youtube_stats:
  view_count: 0
  like_count: 4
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

Isomorphic Labs, a spin-off from Google DeepMind focused on AI-driven drug discovery, developed a bespoke, frameworkless machine learning serving platform to overcome the limitations of managed services and open-source frameworks like Ray Serve.
The team’s primary motivation was to handle unique workloads where predictions hold accelerators for minutes rather than milliseconds, requiring efficient scale-to-zero capabilities, durable state management, and the ability to preempt batch jobs with interactive requests.
By building directly on Kubernetes and cloud-native services like Google Cloud Pub/Sub and BigTable, they created a stateless architecture anchored by an asynchronous queue and a deterministic result store, which eliminated idle compute costs and simplified multi-step inference graph orchestration.
Key lessons from their journey include the importance of starting with simple, high-ceiling primitives and avoiding premature optimization, such as removing a redundant Redis cache layer that caused data loss and latency issues.
This approach allowed them to maintain full control over their infrastructure, enabling seamless migrations of backend services and efficient scaling across thousands of models without the rigidity of traditional ML frameworks.

# Main Points

|   # | Main point                                                                                                                                                            |
| --: | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | Isomorphic Labs builds a generalizable AI drug design engine unifying structure prediction, binding affinity, and generative design.                                  |
|   2 | The team runs inference on Google Kubernetes Engine using ML framework-agnostic Python graphs that combine models with pre- and post-processing logic.                |
|   3 | Workloads include interactive researcher requests and massive batch jobs, with each prediction holding an accelerator for several minutes.                            |
|   4 | The initial serving platform used Vertex AI, which provided quick deployment but lacked control over hardware, compute efficiency, and integrated traffic patterns.   |
|   5 | The second iteration adopted Ray Serve for distributed Python-native serving, which improved visibility but introduced dual schedulers and baseline compute overhead. |
|   6 | Ray Serve’s in-memory request handling and concurrency-based scaling were ill-suited for long-running accelerator tasks requiring durable state.                      |
|   7 | The team decided to build a bespoke frameworkless serving platform directly on Kubernetes to eliminate framework overhead and gain full control.                      |
|   8 | The core architecture uses stateless workers backed by asynchronous queues, with a stateless HTTP gateway mediating all client-worker communication.                  |
|   9 | A result store backed by Google Cloud Storage caches deterministic predictions using a hash of the input and worker identifier to avoid recomputation.                |
|  10 | A status store in BigTable tracks pending requests to prevent duplicate processing, while Pub/Sub manages message delivery to worker pods.                            |
|  11 | Multi-step inference graphs are orchestrated using a re-enter, check, and sleep pattern where parent workers suspend while children process.                          |
|  12 | Scale-to-zero is achieved using Keda to wake deployments from zero replicas based on queue metrics, ensuring no idle accelerator costs.                               |
|  13 | High-priority jobs preempt low-priority ones using native Kubernetes priority classes, with safe message recovery via Pub/Sub lease expiration.                       |
|  14 | The platform scales horizontally by pushing state to managed cloud services like GCS, Pub/Sub, and BigTable, keeping the Kubernetes layer stateless.                  |
|  15 | A lightweight Python SDK allows researchers to define workers by subclassing a worker class and implementing a handle message function.                               |
|  16 | The team avoided early optimization by removing a Redis cache layer that caused key evictions and recomputations, querying GCS directly instead.                      |
|  17 | The status store was migrated from Redis to Cloud BigTable using a dual-writing strategy to handle connection limits and scale in-flight state.                       |
|  18 | Cloud limits on Pub/Sub topics were mitigated through strict garbage collection and horizontal sharding across multiple GCP projects.                                 |
|  19 | Model management leverages GitOps with YAML definitions compiled by Kapitan and synced via Argo CD, avoiding the need for a dedicated model registry.                 |
|  20 | The design prioritizes high-ceiling primitives and clean interfaces to maintain simplicity while supporting scalability and rapid iteration.                          |

# Video

[![Video thumbnail](https://img.youtube.com/vi/fAZ-8I62m5s/hqdefault.jpg)](https://www.youtube.com/watch?v=fAZ-8I62m5s)

[Watch on YouTube](https://www.youtube.com/watch?v=fAZ-8I62m5s)
