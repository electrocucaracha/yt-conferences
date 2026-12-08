---
layout: default
title: "Composing Inference on Kubernetes: Gateway,... Karena Angell, Red Hat & Alex Chircop, Google"
nav_order: 127
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Karina Angel and Alex Kirkup argue that production AI inference on Kubernetes is often fragmented into closed verticals, and they propose a composable architecture where gateway, scheduling, servin..."
resource: "https://www.youtube.com/watch?v=02tyAmdoleQ"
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

Karina Angel and Alex Kirkup argue that production AI inference on Kubernetes is often fragmented into closed verticals, and they propose a composable architecture where gateway, scheduling, serving, and observability function as open, swappable layers.
They define composability across six dimensions—workload, control flow, resource, information, human-agent, and architectural—to ensure systems remain understandable, reusable, and changeable without re-platforming.
The presentation details how nested workloads like RAG and agentic execution require dynamic control flow and resource allocation, emphasizing the need for standardized interfaces such as the Kubernetes Gateway API and OpenTelemetry to maintain stability.
By decoupling these components, teams can swap serving engines like vLLM or SGLang and routing implementations without breaking client applications or losing observability.
Ultimately, this approach transforms inference into a flexible platform capability, enabling independent evolution of components while preserving security isolation, state management, and efficient resource utilization across multi-tenant clusters.

# Main Points

|   # | Main point                                                                                                                                                |
| --: | --------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | Production inference on Kubernetes often suffers from siloed gateways, serving images, and observability tools.                                           |
|   2 | Composability in AI is the ability to assemble capabilities into larger systems while keeping parts understandable, reusable, and changeable.             |
|   3 | Workload composability involves nesting atomic inference calls within RAG, agentic execution, and enterprise business workflows.                          |
|   4 | Building separate silos for chat, RAG, and agents leads to duplicated routing, scheduling, and telemetry costs.                                           |
|   5 | Shared multi-team clusters face issues with model endpoint dependencies, static routing rules, and lack of observability for tail latency.                |
|   6 | A composable architecture consists of six layers: Kubernetes control plane, accelerator management, gateway, scheduler, serving, and observability.       |
|   7 | Control flow composability distinguishes between static patterns for predictable latency and dynamic patterns for flexibility.                            |
|   8 | Agentic workloads require security isolation, durable state management, and infrastructure efficiency via fast suspend and resume.                        |
|   9 | Resource composability relies on Dynamic Resource Allocation (DRA) to advertise GPUs, TPUs, and DPUs for topology-aware placement.                        |
|  10 | Schedulers like Kube Volcano and Kai manage multi-tenant fairness, quota admission, and preemption for interactive and batch workloads.                   |
|  11 | The gateway handles admission and routing, while the endpoint picker selects specific replicas based on queue depth and KV cache state.                   |
|  12 | Standardized interfaces via the Kubernetes Gateway API allow swapping endpoint pickers without changing client code.                                      |
|  13 | Information composability requires tracing knowledge, routing context, state, and provenance across every hop using OpenTelemetry.                        |
|  14 | W3C trace parent context propagation stitches spans into a single trace for end-to-end latency and cost attribution.                                      |
|  15 | Serving engines like vLLM and SGLang evolve faster than the platform, requiring stable contracts to avoid re-platforming.                                 |
|  16 | Human-agent composability involves humans defining goals and policies while agents execute in sandboxes with evidence handoffs.                           |
|  17 | Delegating tasks to agents does not automatically grant authority or accountability, requiring clear decision ownership.                                  |
|  18 | Infrastructure efficiency is improved by using high-density actor runtimes and sub-second RAM suspend/resume for idle agents.                             |
|  19 | Security isolation is enforced through projects like OpenShell for policy boundaries and gVisor for kernel-level isolation.                               |
|  20 | Architectural composability allows independent swapping of gateways, schedulers, and serving engines without disrupting live traffic.                     |
|  21 | Diagnosing platform issues requires checking specific boundaries: control flow for queuing, resources for starvation, and information for latency spikes. |
|  22 | Teams should verify if they can swap serving engines or gateways while preserving client contracts and observability.                                     |
|  23 | Effective composability ensures GPUs, TPUs, and nested workloads are absorbed without forking the platform or accumulating tech debt.                     |

# Video

[![Video thumbnail](https://img.youtube.com/vi/02tyAmdoleQ/hqdefault.jpg)](https://www.youtube.com/watch?v=02tyAmdoleQ)

[Watch on YouTube](https://www.youtube.com/watch?v=02tyAmdoleQ)
