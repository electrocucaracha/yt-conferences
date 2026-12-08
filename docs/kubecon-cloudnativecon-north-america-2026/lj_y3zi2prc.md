---
layout: default
title: "Stop Writing Secrets Into YAML: A Rotation-First Identity... Fabrizio Sgura, Veritas Automata"
nav_order: 70
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Fabian Gura, Chief Engineer at Veritas Automata, presents a session challenging the common Kubernetes practice of storing static secrets in YAML files, arguing that this approach creates significan..."
resource: "https://www.youtube.com/watch?v=lj_y3zI2Prc"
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

Fabian Gura, Chief Engineer at Veritas Automata, presents a session challenging the common Kubernetes practice of storing static secrets in YAML files, arguing that this approach creates significant security risks due to base64 encoding rather than true encryption.
He introduces a progressive security architecture that moves from static credentials to short-lived tokens, workload identities, and dynamic secret issuance, emphasizing that the best secret is one that is never stored.
The presentation details key components such as SPIFFE and Spire for establishing cryptographic workload identities, OpenBao for managing dynamic credentials with limited lifetimes, and the External Secrets Operator for bridging external secret managers with Kubernetes.
Gura highlights operational problems like infinite credential lifetimes, broad blast radii, and manual rotation difficulties, advocating for automated renewal and revocation mechanisms to reduce systemic failure modes.
He concludes by recommending a phased migration strategy that leverages existing Kubernetes features like projected tokens before adopting complex identity platforms, ensuring that security improvements are practical, measurable, and do not break application compatibility.

# Main Points

|   # | Main point                                                                                                                                                                                                                   |
| --: | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | The session challenges the common Kubernetes practice of storing static secrets in YAML files, advocating for a shift toward dynamic workload identity and short-lived credentials.                                          |
|   2 | Key technologies discussed include SPIFFE, Spire, SVID, OpenBao, Kubernetes Secrets, External Secrets Operator, Sealed Secrets, and cert-manager.                                                                            |
|   3 | SPIFFE is an open standard for establishing workload security identities independently of the runtime environment, enabling identity rotation without certificate management overhead.                                       |
|   4 | Spire serves as the SPIFFE runtime implementation, verifying cryptographic identities and issuing SVIDs, which are short-lived identity documents like JWTs or X509 certificates.                                            |
|   5 | OpenBao is an open-source fork of HashiCorp Vault used to manage secrets, keys, and their lifecycle, particularly for issuing dynamic credentials when external systems require traditional authentication.                  |
|   6 | Native Kubernetes Secrets are base64-encoded rather than encrypted, making them vulnerable to exposure if cluster access is compromised, and they do not automatically expire.                                               |
|   7 | The External Secrets Operator synchronizes secrets from external management systems into Kubernetes, while Sealed Secrets allows encrypted secrets to be safely stored in Git repositories.                                  |
|   8 | A core security principle is that the best secret is the one never created, prioritizing workload identity over static passwords to reduce blast radius and operational risk.                                                |
|   9 | Static credentials pose significant risks including infinite lifetimes, broad blast radius if reused across applications, and the complexity of manual rotation across teams.                                                |
|  10 | Kubernetes Token Request API provides a migration step by issuing short-lived, audience-restricted service account tokens, eliminating the need for permanent token secrets.                                                 |
|  11 | Spire agents on nodes communicate with a Spire server to verify workload identity using metadata like namespace and service account, issuing short-lived SVIDs for secure service-to-service communication.                  |
|  12 | For external dependencies like databases that do not support SPIFFE, OpenBao can generate temporary database users with specific permissions and leases, allowing for automated revocation upon workflow completion.         |
|  13 | The Secret Store CSI Driver is recommended for mounting secrets into pods as a security best practice, aligning with CKA and CKS certification standards.                                                                    |
|  14 | Cert-manager automates certificate issuance and lifecycle management, ensuring proper expiration and renewal without manual intervention.                                                                                    |
|  15 | The recommended architecture is layered, progressively replacing static credentials with projected tokens, then SPIFFE identities, and finally dynamic credentials, while maintaining compatibility for legacy applications. |
|  16 | Workloads should not require redeployment when identity or credential lifecycles change; renewal and revocation must be automated architectural features rather than manual procedures.                                      |
|  17 | Teams should start by shrinking credential lifetimes to force the resolution of operational issues, using existing Kubernetes capabilities before introducing additional infrastructure.                                     |
|  18 | The goal is to reduce dependency on stored secrets and operational complexity, avoiding the creation of unmanageable system collections while ensuring security exposure is minimized.                                       |

# Video

[![Video thumbnail](https://img.youtube.com/vi/lj_y3zI2Prc/hqdefault.jpg)](https://www.youtube.com/watch?v=lj_y3zI2Prc)

[Watch on YouTube](https://www.youtube.com/watch?v=lj_y3zI2Prc)
