---
layout: default
title: "Extending Envoy for Secure, Scalable Connectivity - Basundhara Chakrabarty & Hong Sng, Databricks"
nav_order: 210
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Basu and Hong from Databricks’ network platform team presented how they leverage Envoy and dynamic modules to provide secure, scalable connectivity for AI applications running in agent sandboxes."
resource: "https://www.youtube.com/watch?v=eksnQqxu9Qk"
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

Basu and Hong from Databricks’ network platform team presented how they leverage Envoy and dynamic modules to provide secure, scalable connectivity for AI applications running in agent sandboxes.
To address the challenge of routing traffic to tens of millions of short-lived microVM workloads at a regional scale, they developed a custom Rust-based dynamic module cluster that utilizes EDS for service discovery and modular load balancing, effectively offloading expensive operations from Envoy’s main thread to Rust’s Tokio runtime.
On the data plane, they implemented a multi-tenant node-level Envoy proxy to enforce strict tenant isolation, ensuring that credentials remain hidden from guests, traffic is accurately attributed for billing and auditing, and access to privileged resources is mediated by trusted host services.
By applying the same dynamic modules across individual filter chains for each tenant, Databricks successfully transitioned its architecture from single-tenant to multi-tenant in a matter of months, maintaining high performance through parallel worker threads and minimal configuration updates during high-churn scenarios.
The presentation highlighted that Envoy’s extensibility via dynamic modules is a critical architectural strength, enabling rapid development and robust security while contributing valuable features like network namespace matching back to the open-source community.

# Main Points

|   # | Main point                                                                                                                                                                         |
| --: | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | Databricks uses Envoy and dynamic modules to provide secure, scalable connectivity for AI applications running in agent sandboxes.                                                 |
|   2 | The networking layer evolved to support short-lived, dynamic microVM workloads that churn frequently at a regional scale.                                                          |
|   3 | Two primary challenges addressed are handling the scale of millions of workloads and ensuring strict tenant isolation.                                                             |
|   4 | Traffic routing occurs at two layers: a regional ingress Envoy for scale and a node-level multi-tenant Envoy for isolation.                                                        |
|   5 | The regional ingress uses a custom Rust-based dynamic module cluster instead of individual routes per workload to avoid expensive CDS updates.                                     |
|   6 | This custom cluster design splits functionality into service discovery via EDS and modular load balancing.                                                                         |
|   7 | Moving expensive service discovery operations to Rust's Tokio runtime offloads work from Envoy's single main thread, enabling scaling to millions of workloads.                    |
|   8 | The custom cluster creates native Envoy hosts, allowing standard features like connection pooling and health checks to function without modification.                              |
|   9 | Node-level security relies on microVMs with isolated network namespaces, where all ingress and egress traffic is mediated by the host Envoy.                                       |
|  10 | Key security goals include preventing guest access to credentials, attributing traffic to specific namespaces for billing and audit, and mediating access to privileged resources. |
|  11 | Dynamic modules are reused across filter chains to provide each tenant with isolated connection pools, cryptographic identities, and specific access controls.                     |
|  12 | This modular architecture allowed Databricks to transition from single-tenant to multi-tenant infrastructure quickly with a small engineering team.                                |
|  13 | Network policies are parsed and enforced using background threads implemented via dynamic modules to maintain performance.                                                         |
|  14 | Data path traffic is handled by Envoy's parallel worker threads to prevent noisy neighbor issues among tenants.                                                                    |
|  15 | Shared networking resources are protected through mechanisms like load shedding and overload management.                                                                           |
|  16 | Security enforcement includes host-provided cryptographic certificates, kernel-level network isolation, and policy-mediated access to storage.                                     |
|  17 | Performance under high churn is optimized by minimizing disruptions to Envoy's main thread and updating only the smallest necessary configuration sets per tenant.                 |
|  18 | Databricks contributed features like network namespace matching to the Envoy open-source project.                                                                                  |

# Video

[![Video thumbnail](https://img.youtube.com/vi/eksnQqxu9Qk/hqdefault.jpg)](https://www.youtube.com/watch?v=eksnQqxu9Qk)

[Watch on YouTube](https://www.youtube.com/watch?v=eksnQqxu9Qk)
