---
layout: default
title: "Supply Chain, Runtime and SDLC: A Cloud Native Security... Dr. Constanze Roedig, fusioncore.ai"
nav_order: 204
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Constance, a CNCF ambassador specializing in runtime security, presents a comprehensive overview of cloud-native security across three critical domains: software consumption, the software developme..."
resource: "https://www.youtube.com/watch?v=Kh8sdVNRg6I"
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

Constance, a CNCF ambassador specializing in runtime security, presents a comprehensive overview of cloud-native security across three critical domains: software consumption, the software development lifecycle (SDLC), and runtime operations.
In the supply chain, she emphasizes the necessity of maintaining complete and trusted software inventories, highlighting the importance of Software Bill of Materials (SBOMs) for compliance and the use of cryptographic signatures and attestations to ensure integrity and non-repudiation.
Regarding the SDLC, the talk focuses on GitOps workflows where identity, secrets management, and policy enforcement are paramount, noting that the rise of AI agents necessitates frequent secret rotation and strict access controls to prevent unauthorized actions.
For runtime security, she distinguishes between signature-based detection, anomaly detection, and stateful analysis, recommending tools like Falco and Kyverno for rule enforcement and isolation strategies ranging from network segmentation to confidential containers.
The presentation concludes by addressing the evolving threat landscape in 2026, where AI agents accelerate zero-day exploitation and secret theft, thereby reinforcing the enduring principles of defense in depth, zero trust, and rigorous key protection.

# Main Points

|   # | Main point                                                                                                                                                                                       |
| --: | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
|   1 | Constance, a CNCF ambassador focused on runtime security, outlines three major areas of cloud-native security: software consumption, the software development lifecycle, and runtime operations. |
|   2 | As a software consumer, maintaining an up-to-date and complete inventory of running components is critical for compliance and exposure management.                                               |
|   3 | Inventory completeness is a technical challenge, while ensuring the inventory is end-to-end trusted prevents issues from smuggled or tampered components.                                        |
|   4 | In the SDLC, identity and secrets management are essential for GitOps workflows, requiring full audit trails, process controls, and quality assurance.                                           |
|   5 | Provenance and attestation are necessary to verify that software has been tested and signed off before it enters another party's inventory.                                                      |
|   6 | Runtime security requires comparing live inventory against the Git repository to detect drift, where the actual state differs from the intended state.                                           |
|   7 | Modeling behavior and detecting zero-day anomalies are key runtime tasks, alongside debugging and triage to identify what went wrong when failures occur.                                        |
|   8 | The Software Bill of Materials (SBOM) defines software contents and is mandated by executive orders, though SBOMs cannot be assumed to be complete or perfectly accurate.                        |
|   9 | Cryptographic signatures provide integrity and non-repudiation, ensuring that specific individuals are accountable for commits and changes.                                                      |
|  10 | Quantum cryptography primarily requires updating cryptographic curves, while the underlying process of signing remains unchanged.                                                                |
|  11 | Attestation combines evidence with a signature to verify claims, with hardware attestation offering higher security levels for government-grade applications.                                    |
|  12 | In the SDLC, tools like Flux and Argo facilitate GitOps, while identity providers like Keycloak and certificate managers ensure secure access and certificate issuance.                          |
|  13 | AI agents increase the risk of secret leakage, necessitating frequent rotation and strict control over the permissions and scope of long-lived credentials.                                      |
|  14 | Policy automation is crucial for enforcing decisions, with Kyverno serving as a prominent CNCF project for user-friendly policy management and admission control.                                |
|  15 | Runtime detection methods include signatures for known adversaries and anomaly detection for deviations from expected behavior, often combined for better accuracy.                              |
|  16 | Stateful analysis correlates events over time to identify complex threats, though it requires more effort than signature or anomaly-based detection.                                             |
|  17 | Rule engines like Falco and KubeScape allow for the expression of security rules, which should be tested, signed, and stored in Git repositories for version control.                            |
|  18 | Isolation strategies range from network and identity isolation to hardware-level confidential containers, with the choice depending on the accepted risk level and cost.                         |
|  19 | Cryptography protects data in transit and at rest, with service meshes providing end-to-end encryption between pods.                                                                             |
|  20 | The rise of AI agents creates a landscape of zero-day vulnerabilities and rapid exploitation, making runtime detection more critical than relying solely on known CVEs.                          |
|  21 | AI agents can exploit stolen secrets and keys within minutes, highlighting the need for robust secret protection and close runtime monitoring.                                                   |
|  22 | Fundamental security principles such as defense in depth, zero trust, and protecting keys remain essential in the era of AI agents.                                                              |

# Video

[![Video thumbnail](https://img.youtube.com/vi/Kh8sdVNRg6I/hqdefault.jpg)](https://www.youtube.com/watch?v=Kh8sdVNRg6I)

[Watch on YouTube](https://www.youtube.com/watch?v=Kh8sdVNRg6I)
