---
layout: default
title: "PKI Done Easy with Pod Certificates and... Taahir Ahmed, Google & Stanislav Láznička, Microsoft"
nav_order: 343
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "At CubeCon, Google and Microsoft engineers presented new Kubernetes features, Pod Certificates and Cluster Trust Bundles, designed to simplify Public Key Infrastructure (PKI) management by automati..."
resource: "https://www.youtube.com/watch?v=XpmhDoiNDIY"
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

At CubeCon, Google and Microsoft engineers presented new Kubernetes features, Pod Certificates and Cluster Trust Bundles, designed to simplify Public Key Infrastructure (PKI) management by automating secure certificate issuance, rotation, and trust distribution.
The presentation highlighted that previous methods, such as manually syncing ConfigMaps and handling private keys, were inefficient and prone to errors, whereas the new features allow the kubelet to generate private keys locally and request certificates via a standardized API, ensuring minimal key exposure and atomic updates.
Cluster Trust Bundles replace the need for duplicate ConfigMaps by providing cluster-scoped objects that distribute trust anchors efficiently, while the system enforces short-lived certificates and strict node restrictions to enhance security.
Although Kubernetes currently requires users to bring their own signer implementations, such as the demo tool TinyCert, the roadmap includes built-in signers for service DNS and SPIFFE identities, aiming to eventually replace traditional service account tokens with proof-of-possession credentials.
The speakers concluded by emphasizing that these features are intended to solve complex certificate challenges natively within the platform, reducing the burden on developers to manage TLS infrastructure manually.

# Main Points

|   # | Main point                                                                                                           |
| --: | -------------------------------------------------------------------------------------------------------------------- |
|   1 | Kubernetes 1.37 introduces Pod Certificates and Cluster Trust Bundles to simplify PKI management.                    |
|   2 | Pod Certificates automate secure certificate issuance and rotation for workloads.                                    |
|   3 | The kubelet generates private keys locally, ensuring they never leave the node.                                      |
|   4 | Private keys are stored in the pod file system within a temporary folder to minimize exposure.                       |
|   5 | The API server enforces node restrictions, preventing kubelets from requesting certificates for pods on other nodes. |
|   6 | Certificate lifetimes are constrained to 24 hours for Kubernetes.io signers and 91 days for others.                  |
|   7 | Cluster Trust Bundles are cluster-scoped objects that replace the need to synchronize ConfigMaps across namespaces.  |
|   8 | Trust bundles can be accessed via field selectors by signer name or label selectors for specific subsets.            |
|   9 | A projected volume source allows pods to mount trust bundles into their file system.                                 |
|  10 | Currently, users must bring their own signer implementation as no built-in signers exist in Kubernetes.              |
|  11 | TinyCert is a demo signer supporting service DNS and SPIFFE certificate issuance.                                    |
|  12 | Multiple signer implementations can coexist within the same cluster without locking users in.                        |
|  13 | The SPIFFE file system delivery specification standardizes how certificates and keys are stored and read.            |
|  14 | Credential bundles combine private keys and certificate chains in a single file for atomic rotation.                 |
|  15 | Agent Substrate uses Pod Certificates for control plane communication security.                                      |
|  16 | Future plans include built-in signers for Kubernetes service DNS and SPIFFE identities.                              |
|  17 | Cluster Trust Bundles will eventually replace ConfigMaps for API server CA trust injection.                          |
|  18 | Integration with public CAs like Let's Encrypt is limited by rate limits.                                            |
|  19 | Cross-cluster federation is possible by sharing trust bundles and applying appropriate labels.                       |
|  20 | Applications must monitor file system changes to detect certificate rotations within five minutes.                   |

# Video

[![Video thumbnail](https://img.youtube.com/vi/XpmhDoiNDIY/hqdefault.jpg)](https://www.youtube.com/watch?v=XpmhDoiNDIY)

[Watch on YouTube](https://www.youtube.com/watch?v=XpmhDoiNDIY)
