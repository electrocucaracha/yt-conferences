---
layout: default
title: "Kubernetes Secrets Were a Bad Idea. Now What? - Maxime Coquerel, Royal Bank of Canada (RBC)"
nav_order: 26
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Maxime Cockerel, a principal cloud security architect at RBC, presents a critical analysis of why leveraging native Kubernetes secrets is a security risk, arguing that etcd functions merely as a ke..."
resource: "https://www.youtube.com/watch?v=_HYuagiaBK0"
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

Maxime Cockerel, a principal cloud security architect at RBC, presents a critical analysis of why leveraging native Kubernetes secrets is a security risk, arguing that etcd functions merely as a key-value store rather than a secure vault.
He highlights four primary weaknesses: secrets are stored in etcd with only base64 encoding rather than encryption, accessing secret metadata requires broad permissions that expose content, there is no built-in lifecycle management for expiration or renewal, and direct pod access allows unauthorized viewing of secret data.
To mitigate these risks, Cockerel recommends a three-tiered approach to maturity, starting with encrypting etcd using customer-managed keys, ensuring secrets are kept out of Git repositories, and utilizing external secret management solutions.
He specifically advocates for using tools like the Secret Store CSI driver or OpenBao agent to mount secrets as files at runtime, thereby treating external services like Azure Key Vault as the true source of truth.
The presentation concludes with a strong recommendation to implement encryption at rest, strictly audit identity and access controls, and replace native Kubernetes secrets with dedicated vault solutions to enhance overall cluster security.

# Main Points

|   # | Main point                                                                                                                                      |
| --: | ----------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | Kubernetes secrets are stored in etcd as base64 encoded data rather than encrypted content, exposing them to potential risks.                   |
|   2 | Etcd functions as a key-value store and is not a secure vault for managing sensitive credentials.                                               |
|   3 | On-premises Kubernetes clusters often lack encryption for etcd using customer managed keys, creating a significant security weakness.           |
|   4 | Accessing secret metadata requires advanced permissions, meaning users with get, list, or watch capabilities can view secret contents.          |
|   5 | Kubernetes secrets lack lifecycle management features, preventing the definition of expiration dates or automatic renewal.                      |
|   6 | Direct access to a pod allows users to view the Kubernetes secrets mounted within that environment.                                             |
|   7 | Encrypting etcd with a customer managed key is recommended as the first step to harden Kubernetes clusters.                                     |
|   8 | Managed Kubernetes services like Azure Kubernetes Service support creating customer managed keys to encrypt etcd.                               |
|   9 | Storing secrets in Git repositories is discouraged because access to the repository exposes the secrets.                                        |
|  10 | External secret sources and real vaults should be used instead of etcd to store sensitive data securely.                                        |
|  11 | Solutions such as the external secret operator, CSI driver, or OpenBao agent can integrate external vaults with Kubernetes.                     |
|  12 | Sealed secrets and SOPS are alternative solutions for managing secrets within the Kubernetes ecosystem.                                         |
|  13 | Mounting secrets at runtime is recommended to avoid storing them in the cluster state.                                                          |
|  14 | The secret store CSI driver and OpenBao agent allow secrets to be mounted as files for application use.                                         |
|  15 | Implementing encryption at rest for etcd using customer managed keys is a critical security recommendation.                                     |
|  16 | Identity and audit controls are essential to identify and restrict who can access secrets within the cluster.                                   |
|  17 | Leveraging real vaults like Azure Key Vault with CSI drivers or OpenBao agents provides a more secure alternative to native Kubernetes secrets. |

# Video

[![Video thumbnail](https://img.youtube.com/vi/_HYuagiaBK0/hqdefault.jpg)](https://www.youtube.com/watch?v=_HYuagiaBK0)

[Watch on YouTube](https://www.youtube.com/watch?v=_HYuagiaBK0)
