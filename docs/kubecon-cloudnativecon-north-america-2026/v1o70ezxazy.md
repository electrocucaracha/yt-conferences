---
layout: default
title: "Reduce vLLM Pod Cold Starts with KServe Kernel Caching - Jooho Lee & Vishwa Hiren Gandhi"
nav_order: 99
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: This presentation by Julie from Red Hat and Vishwa from Oracle details how KServe reduces vLLM pod cold start times on Kubernetes by implementing kernel caching.
resource: "https://www.youtube.com/watch?v=v1o70EZXaZY"
youtube_stats:
  view_count: 0
  like_count: 9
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

This presentation by Julie from Red Hat and Vishwa from Oracle details how KServe reduces vLLM pod cold start times on Kubernetes by implementing kernel caching.
The speakers explain that while vLLM offers high-performance inference, its startup process is expensive due to model loading and GPU kernel compilation, which can take over four minutes in a standard deployment.
To address this, they introduce a solution that packages compiled GPU kernels into signed OCI images, allowing new pods to reuse pre-compiled artifacts instead of recompiling them from scratch.
This approach ensures trust and portability across nodes, avoiding the limitations of local ephemeral storage or shared file systems.
Benchmarking results demonstrate that this kernel caching strategy reduces the compilation stage from approximately 35 seconds to just 1.16 seconds, a 96% improvement, and significantly lowers total vLLM startup time.
Additionally, the team highlights that image pulling remains a major bottleneck on new nodes, suggesting that prefetching runtime images alongside kernel caches can further optimize end-to-end pod readiness.

# Main Points

|   # | Main point                                                                                                                                                                         |
| --: | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | VLLM is an open-source inference engine for large language models that optimizes performance through paged attention, continuous batching, and prefix caching.                     |
|   2 | KServe provides a model serving platform on Kubernetes, managing deployment, auto-scaling, and networking for both predictive and generative models.                               |
|   3 | Deploying vLLM via KServe involves defining ServingRuntime and InferenceService custom resources to orchestrate the serving pod and model initialization.                          |
|   4 | The vLLM cold start process includes model download, model loading into GPU memory, graph compilation, CUDA graph capture, and engine initialization.                              |
|   5 | Baseline vLLM startup takes approximately 250 seconds, with model loading accounting for 57% of the time and compilation contributing roughly 14%.                                 |
|   6 | Scaling out to new GPU nodes often requires repeating the entire startup process because new pods do not automatically inherit compiled artifacts from previous pods.              |
|   7 | Kernel caching allows vLLM to reuse previously compiled GPU kernels, reducing startup time by skipping redundant compilation work.                                                 |
|   8 | Runtime compilation is necessary to ensure code compatibility with specific GPU architectures, tensor shapes, data types, and software stack versions.                             |
|   9 | Storing kernel caches in ephemeral storage prevents reuse across pod replacements, necessitating a portable and verifiable storage solution.                                       |
|  10 | The proposed solution packages compiled artifacts as OCI images, signs them with a trusted identity, and verifies the signature before reuse to ensure security and compatibility. |
|  11 | KServe integrates the GPU Kernel Manager (GKM) to capture, package, sign, and distribute kernel caches as OCI artifacts to GPU nodes.                                              |
|  12 | Compatibility checks use workload and compatibility footprints to ensure the cached kernel matches the specific model, runtime image, and configuration of the new pod.            |
|  13 | Testing with Qwen 2.5 32B on NVIDIA L40S GPUs showed that kernel cache reuse reduced torch compile time from 35 seconds to 1.16 seconds, a 96% reduction.                          |
|  14 | Engine initialization time dropped from 55 seconds to 18 seconds when using pre-compiled AOT artifacts, confirming effective cache reuse.                                          |
|  15 | Full pod startup time improved from 11 minutes in a standard cold start to approximately 3 minutes with local model caching and kernel reuse.                                      |
|  16 | Image pulling remains a significant bottleneck on new nodes, taking up to 157 seconds, which can exceed the remaining vLLM startup time after kernel caching.                      |
|  17 | KServe can prefetch runtime images to GPU nodes ahead of time using known workload information to further reduce end-to-end startup latency.                                       |
|  18 | The kernel caching feature is optional and uses Kubernetes-native APIs and OCI standards, making it suitable for disconnected clusters without specialized hardware.               |
|  19 | OCI images are preferred over persistent volumes for kernel caches because they facilitate easier portability, signing, and verification of trusted artifacts.                     |

# Video

[![Video thumbnail](https://img.youtube.com/vi/v1o70EZXaZY/hqdefault.jpg)](https://www.youtube.com/watch?v=v1o70EZXaZY)

[Watch on YouTube](https://www.youtube.com/watch?v=v1o70EZXaZY)
