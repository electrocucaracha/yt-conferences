---
layout: default
title: "Open Policy Agent. (OPA) Intro & Deep Dive - Sebastian Spaink, Apple  & Johan Fylling, Apple"
nav_order: 377
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "In this presentation, OPA maintainers Sebastian Spike and Yan Filing introduce OPA as a general-purpose policy engine designed to centralize and simplify the management of software policies that ar..."
resource: "https://www.youtube.com/watch?v=hAPMuBgV1Go"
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

In this presentation, OPA maintainers Sebastian Spike and Yan Filing introduce OPA as a general-purpose policy engine designed to centralize and simplify the management of software policies that are often scattered across various codebases.
They explain that OPA uses Rego, a declarative domain-specific language, to define policies in a readable manner, allowing organizations to treat policy updates as configuration changes rather than code deployments, which facilitates easier auditing and lifecycle management.
The speakers highlight recent language enhancements, including the introduction of `and` and `or` keywords for improved readability and updated semantics for the `not` keyword to resolve logical pitfalls, with these features set to become standard in the upcoming Rego v2 and OPA 2.0 releases.
Additionally, they discuss runtime improvements such as the ability to compile policies into an Intermediate Representation (IR) for use in Java and Swift libraries, significantly reducing serialization overhead compared to HTTP-based server deployments.
The talk concludes with an overview of performance gains, enhanced decision logging with labels, and updates to community projects like Gatekeeper, OPA Java Wasm, and Conftest, while addressing user interest in integrating OPA as a first-class citizen within major cloud provider permission systems.

# Main Points

|   # | Main point                                                                                                                                                        |
| --: | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | OPA is a general-purpose policy engine designed to centralize scattered software rules and answer the question of what an organization's policy is.               |
|   2 | Rego is OPA's declarative domain-specific language, allowing users to state policy outcomes rather than procedural steps, similar to SQL.                         |
|   3 | OPA treats policies as configuration, enabling updates without code redeployment, and communicates via simple JSON input and output.                              |
|   4 | Decision logging provides an audit trail with policy versions and inputs, helping track historical policy states and improving observability.                     |
|   5 | New Rego features include 'and' and 'or' keywords to simplify conjunctions and disjunctions, enhancing user familiarity and code conciseness.                     |
|   6 | The 'not' keyword semantics have been updated to handle undefined values correctly by using closures, preventing unintended rule failures.                        |
|   7 | Users can enable the new Rego v2 syntax per module by importing 'rego.v2', preparing for the upcoming OPA 2.0 release.                                            |
|   8 | OPA can compile policies into an Intermediate Representation (IR), enabling the creation of native evaluators for languages like Java and Swift.                  |
|   9 | These native evaluators allow OPA to run as a library within applications, reducing serialization overhead and supporting bundle management and decision logging. |
|  10 | Performance improvements in recent releases include optimized compilation, data loading, and reduced memory allocations for large bundles.                        |
|  11 | Decision logs can now be enriched with custom labels to provide better context for debugging and observability.                                                   |
|  12 | Configuration validation has been improved and rewritten in Rego to warn users about incorrect keys and support future enhancements.                              |
|  13 | Gatekeeper, a Kubernetes admission controller built on OPA, offers granular mutation policies, multi-cluster management, and improved stability.                  |
|  14 | OPA Java Wasm allows Rego policies to be compiled to WebAssembly and executed on any JVM runtime via the Endive project.                                          |
|  15 | Conftest is a tool for testing configuration files like Terraform and Dockerfiles using Rego, with support for new parsers and signed releases.                   |
|  16 | The OPA ecosystem includes additional projects such as the OPA Control Plane, Envoy plugin, and Regal for linting.                                                |
|  17 | Community interest exists for integrating OPA as a first-class citizen in cloud provider IAM systems, though no direct roadmap was confirmed.                     |

# Video

[![Video thumbnail](https://img.youtube.com/vi/hAPMuBgV1Go/hqdefault.jpg)](https://www.youtube.com/watch?v=hAPMuBgV1Go)

[Watch on YouTube](https://www.youtube.com/watch?v=hAPMuBgV1Go)
