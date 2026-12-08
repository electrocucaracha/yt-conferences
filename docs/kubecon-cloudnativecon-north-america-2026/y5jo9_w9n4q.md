---
layout: default
title: "In-Toto: Experiences a Few Million... James C., Sivana H., Aditya Sirish A Y. & Santiago T."
nav_order: 240
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "This panel discussion explores the widespread adoption and practical application of in-toto attestations in securing software supply chains, featuring insights from industry leaders at Datadog, Blo..."
resource: "https://www.youtube.com/watch?v=Y5jO9_W9n4Q"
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

This panel discussion explores the widespread adoption and practical application of in-toto attestations in securing software supply chains, featuring insights from industry leaders at Datadog, Bloomberg, and academic researchers.
Datadog highlights its strategy of simplifying attestation creation through OIDC integration, enabling the collection of over two million attestations monthly to enforce policy at critical deployment stages.
Bloomberg emphasizes the necessity of in-toto for regulatory compliance, utilizing both standard and bespoke predicates to verify build integrity in a regulated environment.
Research findings indicate that while the ecosystem has generated 42 million attestations across 150,000 components, significant fragmentation in storage locations and discovery mechanisms poses challenges for downstream consumers.
The speakers conclude that despite the rise of AI-driven development, the fundamental security primitives remain unchanged, and the community must focus on standardizing policy verification and improving interoperability to create a seamless, trust-based supply chain.

# Main Points

|   # | Main point                                                                                                                                            |
| --: | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | InToto is an 11-year-old CNCF project focused on supply chain security through attestations.                                                          |
|   2 | DataDog uses InToto to improve internal image supply chain security by making attestation creation easy via OIDC and ephemeral keys.                  |
|   3 | DataDog collects over two million attestations monthly, shifting from monitoring to enforcement at deployment and pre-merge stages.                   |
|   4 | Bloomberg utilizes InToto to meet regulatory requirements by capturing specific build evidence and understanding software provenance.                 |
|   5 | The InToto ecosystem is fragmented, with attestations stored in five to seven different locations per component, complicating discovery.              |
|   6 | Research indicates 42 million attestations and 150,000 components using software attestations were found in the wild as of June.                      |
|   7 | The InToto attestation framework aims to standardize policy verification without mandating a specific policy engine.                                  |
|   8 | A major gap exists in the open source community for distributing key material and producer policies, unlike internal setups using Sigstore.           |
|   9 | Consumers struggle to verify public artifacts due to the lack of a standard format for declaring expected attestations and key rotations.             |
|  10 | InToto is designed to be extensible, allowing organizations to create bespoke predicate types for specific needs.                                     |
|  11 | The rise of AI and agentic software development requires integrating InToto into new tools, though fundamental supply chain threats remain unchanged. |
|  12 | DataDog stores attestations in a key-value store indexed by artifact digest, querying them on the fly using Rego.                                     |
|  13 | The InToto project offers Archavister, a subproject designed to host internal attestation stores for easier querying.                                 |
|  14 | The goal is to create a seamless, transparent validation layer for software supply chains, similar to how TLS works for users.                        |
|  15 | As human involvement in code review decreases, attestations and policy enforcement become the primary security controls.                              |

# Video

[![Video thumbnail](https://img.youtube.com/vi/Y5jO9_W9n4Q/hqdefault.jpg)](https://www.youtube.com/watch?v=Y5jO9_W9n4Q)

[Watch on YouTube](https://www.youtube.com/watch?v=Y5jO9_W9n4Q)
