---
layout: default
title: "Every Kubernetes Object Deserves an Identity: The SPIFFE... Arndt Schwenkschuster, Defakto Security"
nav_order: 39
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "An Sheng Schuster, a SPIFFE maintainer, presents the SPIFFE Broker API, a new standard designed to assign cryptographic identities to arbitrary Kubernetes objects, such as Custom Resource Definitio..."
resource: "https://www.youtube.com/watch?v=E0YqfXcXMss"
youtube_stats:
  view_count: 102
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

An Sheng Schuster, a SPIFFE maintainer, presents the SPIFFE Broker API, a new standard designed to assign cryptographic identities to arbitrary Kubernetes objects, such as Custom Resource Definitions (CRDs), rather than just workloads.
The talk highlights the security limitations of current operator identity patterns, which often rely on static keys or shared service accounts that lack fine-grained control and provenance.
By leveraging the Broker API, controllers like Flux and Istio can request specific SPIFFE IDs for individual objects, enabling external systems to authorize actions based on precise object references and annotations.
Schuster details practical implementations, including Flux 2.10’s support for CRD identities and ongoing work to integrate the API with Istio’s ambient mode and the External Secrets Operator to eliminate static secrets.
The presentation concludes with a vision for all Kubernetes operators to act as SPIFFE brokers, providing platform teams, resource owners, and security teams with standardized, auditable, and fine-grained identity management across clusters.

# Main Points

|   # | Main point                                                                                                                                                                            |
| --: | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | SPIFFE is used for service authentication, identity layers across hybrid environments, hardware attestation, and agent identity.                                                      |
|   2 | The SPIFFE ID is a URI structure comprising a trust domain and a path that can represent workloads or infrastructure locators.                                                        |
|   3 | SPIFFE provides SVIDs in formats like X.509 certificates and JVIDs, delivered via the Workload API which distributes both credentials and trust bundles.                              |
|   4 | The Kubernetes operator pattern mirrors state between Kubernetes resources and external systems, with common examples including Flux and External Secrets Operator.                   |
|   5 | Current identity patterns for operators include static keys, shared service accounts, and per-team service accounts, all of which have security or management drawbacks.              |
|   6 | The SPIFFE Broker API allows Kubernetes objects, such as CRDs, to have dedicated SPIFFE IDs rather than just workload or pod identities.                                              |
|   7 | This approach enables fine-grained authorization where external systems can verify the specific object acting on behalf of the controller.                                            |
|   8 | The SPIFFE issuer attests objects by accessing the Kubernetes API server or kubelet to retrieve metadata, namespaces, and annotations for ID derivation.                              |
|   9 | Built-in reference types in the SPIFFE spec include Kubernetes object references with group, plural, namespace, name, and UID for instance tracking.                                  |
|  10 | The Broker API supports extensible custom references for non-Kubernetes scenarios, such as VMs, systemd, or cloud resources, allowing custom attestation plugins.                     |
|  11 | Flux 2.10 supports SPIFFE identifiers for its CRDs, enabling the replacement of static secrets and shared service accounts with fine-grained identities.                              |
|  12 | Argo CD is currently exploring integration of the Broker API to manage identities for app sources, destinations, and remote cluster access.                                           |
|  13 | Istio uses standard SPIFFE specs in sidecar mode, but requires the Broker API in ambient mode to provide pod-specific identities to the shared C-Tunnel service.                      |
|  14 | External Secrets Operator is a theoretical use case where the Broker API could prevent static secrets in the cluster by issuing identities for specific Vault secrets.                |
|  15 | The vision is for every operator to become a SPIFFE broker, providing standardized identity, provenance, and auditing for operator builders, platform teams, and security teams.      |
|  16 | SPIFFE helps manage identity across multiple clusters with different PKI environments by providing a standardized identity layer and centralized trust management.                    |
|  17 | The SPIFFE specification is actively maintained, with implementations available in Spire and other projects, and the community invites feedback through their special interest group. |

# Video

[![Video thumbnail](https://img.youtube.com/vi/E0YqfXcXMss/hqdefault.jpg)](https://www.youtube.com/watch?v=E0YqfXcXMss)

[Watch on YouTube](https://www.youtube.com/watch?v=E0YqfXcXMss)
