---
layout: default
title: "GPU Observability with eBPF: From Kernel Hooks to... Qasim Sarfraz & Michael Friese, Microsoft"
nav_order: 153
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: Kasim and Mike from Microsoft present how eBPF and the CNCF project Inspector Gadget enable deep observability of GPU workloads on Kubernetes without modifying application code.
resource: "https://www.youtube.com/watch?v=F1_mt2wx8LA"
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

Kasim and Mike from Microsoft present how eBPF and the CNCF project Inspector Gadget enable deep observability of GPU workloads on Kubernetes without modifying application code.
By attaching uprobes to CUDA user-space libraries, the system captures real-time memory allocation and deallocation events, storing this data in BPF maps to track which specific code paths request memory.
The Inspector Gadget framework then enriches this raw telemetry with Kubernetes context, such as pod and namespace details, and exports it as Prometheus metrics or OpenTelemetry profiles to tools like Pyroscope.
This approach allows users to distinguish between different allocation paths, such as KV cache initialization, enabling precise fine-tuning of LLM configurations to avoid out-of-memory issues.
Additionally, the solution integrates NVML data to correlate memory usage with actual GPU device activity, providing a complete view of workload efficiency.
The presentation concludes by demonstrating how to build, package, and deploy these custom gadgets as OCI images using simple CLI commands and Helm charts, highlighting that the tooling is open-source and also powers GPU profiling in Azure Kubernetes Service.

# Main Points

|   # | Main point                                                                                                                                     |
| --: | ---------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | EBPF enables observation of GPU workloads and data export via Inspector Gadget without modifying application code.                             |
|   2 | The tool addresses out-of-memory issues in LLM inference on Kubernetes by providing memory profiles and allocation path visibility.            |
|   3 | EBPF tracks CUDA memory allocation and free calls in real time, allowing filtering by pod and namespace.                                       |
|   4 | Uprobes and uretprobes attach to CUDA user-space libraries to inspect function parameters and return values dynamically.                       |
|   5 | Captured allocation data is stored in BPF maps, which serve as key-value structures for sharing data between kernel and user space.            |
|   6 | Inspector Gadget reads data from BPF maps, enriches it with Kubernetes context, and exports metrics for Prometheus scraping.                   |
|   7 | Profiling captures user stack traces to identify specific application code paths responsible for memory allocation.                            |
|   8 | Allocation profiles group identical call paths by stack IDs in the kernel to efficiently track memory usage origins.                           |
|   9 | Inspector Gadget automatically resolves raw stack IDs into human-readable symbols and serializes data into OpenTelemetry format for Pyroscope. |
|  10 | GPU device state and busyness are monitored using the NVML library rather than eBPF probes to capture utilization metrics.                     |
|  11 | Correlating memory allocation profiles with GPU activity metrics helps determine if allocated memory is actively being used.                   |
|  12 | Gadgets are packaged as signed OCI images containing eBPF programs, optional Wasm modules, metadata YAML, and BTF information.                 |
|  13 | The workflow involves building the image with `ig build`, pushing it to a registry, and running it with `kubectl gadget run`.                  |
|  14 | Gadget metadata defines data fields and parameters, allowing Inspector Gadget to handle export logic without custom exporter code.             |
|  15 | Four official GPU gadgets are provided: top CUDA memory, profile CUDA, GPU top, and GPU top per PID.                                           |
|  16 | Inspector Gadget runs as a daemonset on every node, pulling images and loading eBPF programs to add Kubernetes context to telemetry.           |
|  17 | A single Helm chart installs Inspector Gadget, preconfigures GPU gadgets, and sets up exports to Prometheus and Pyroscope.                     |
|  18 | The tool also functions as a standalone binary for non-Kubernetes Linux hosts and powers GPU profiling in AKS.                                 |
|  19 | Agentic skills are included to allow AI systems to start gadgets, collect data, and suggest cluster optimizations.                             |
|  20 | Performance overhead is generally low due to memory pooling in frameworks like vLLM, but custom gadgets should consider event frequency.       |
|  21 | The project is open source, supports contributions for new hardware like AMD, and offers a concept fest for building custom gadgets.           |

# Video

[![Video thumbnail](https://img.youtube.com/vi/F1_mt2wx8LA/hqdefault.jpg)](https://www.youtube.com/watch?v=F1_mt2wx8LA)

[Watch on YouTube](https://www.youtube.com/watch?v=F1_mt2wx8LA)
