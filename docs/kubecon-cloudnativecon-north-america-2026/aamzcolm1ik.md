---
layout: default
title: "Kubernetes Anonymous: Confessions of... Taylor Thomas, Akuity & Brooks Townsend, Capital One"
nav_order: 189
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: 'In their presentation "Confessions of Kubernetes Cargo Cultists," speakers Brooks and Taylor explore the pitfalls of misusing Kubernetes by forcing it into roles where it is a poor fit, such as ser...'
resource: "https://www.youtube.com/watch?v=aamZcOLm1Ik"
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

In their presentation "Confessions of Kubernetes Cargo Cultists," speakers Brooks and Taylor explore the pitfalls of misusing Kubernetes by forcing it into roles where it is a poor fit, such as serving as a database, API, or authentication model.
They share their personal experiences from both extremes of the spectrum: building a WebAssembly platform without Kubernetes to avoid its constraints, and later working at a company where an over-reliance on Kubernetes led to significant technical debt, high memory usage, and security vulnerabilities.
The speakers argue that while Kubernetes is an excellent execution substrate for containerized workloads, it should not be the default solution for every infrastructure problem, citing examples where tools like NATS, Cilium, and OpenTelemetry provided better solutions for distributed systems and multi-tenancy.
They advise developers to critically evaluate whether a feature truly requires Kubernetes-specific mechanisms like Custom Resource Definitions (CRDs) or if a standard database or event-driven architecture would be more appropriate.
Ultimately, the talk emphasizes that the CNCF ecosystem is broader than Kubernetes, and projects should aim to be compatible with Kubernetes without being strictly dependent on it, allowing for greater flexibility and scalability across diverse workloads.

# Main Points

|   # | Main point                                                                                                                                             |
| --: | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
|   1 | The session introduces the speakers, Brooks and Taylor, who share extensive experience with Kubernetes, Helm, and Wasmer Cloud.                        |
|   2 | The talk identifies common "red flags" in the Kubernetes ecosystem, such as using Kubernetes as a database, API, or authentication model.              |
|   3 | A key theme is that Kubernetes is often a poor fit for non-container workloads, such as WebAssembly components.                                        |
|   4 | The speakers describe building a platform on WasmCloud using Nomad and NATS instead of Kubernetes to better suit their workload requirements.          |
|   5 | They highlight that Kubernetes does not hold an exclusive license on reconciliation loops, which can be implemented in other systems.                  |
|   6 | Avoiding Kubernetes entirely was identified as a "yellow flag" that cost the team adoption opportunities and ecosystem integrations.                   |
|   7 | Brooks currently works at Capital One on a platform that ships containers without using Kubernetes, demonstrating that it is not a required evolution. |
|   8 | Taylor works at Acuity, where the team initially over-relied on Kubernetes for Cargo, leading to high CVEs and memory issues.                          |
|   9 | The team is rearchitecting Cargo 2.0 to move data storage to a real database while retaining Kubernetes only as an execution substrate.                |
|  10 | The speakers advise that CNCF projects should be compatible with Kubernetes but not dependent on it to allow for broader adoption.                     |
|  11 | They recommend asking whether a use case truly requires Kubernetes features before creating Custom Resource Definitions (CRDs).                        |
|  12 | Kubernetes excels at managing infrastructure and application workloads, making it ideal for those specific tasks.                                      |
|  13 | The CNCF ecosystem offers valuable alternatives like NATS, Cilium, OPA, and OpenTelemetry that function well outside of Kubernetes.                    |
|  14 | The core message is to find a balanced approach where Kubernetes is used for its strengths without forcing unsuitable workloads into it.               |

# Video

[![Video thumbnail](https://img.youtube.com/vi/aamZcOLm1Ik/hqdefault.jpg)](https://www.youtube.com/watch?v=aamZcOLm1Ik)

[Watch on YouTube](https://www.youtube.com/watch?v=aamZcOLm1Ik)
