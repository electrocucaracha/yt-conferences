---
layout: default
title: "If It's Shared, It's Vulnerable: Is Kubernetes the Right Platform for... Zvonko Kaiser, NVIDIA"
nav_order: 158
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Yoav Kaiser from Mirantis explains that confidential compute reverses the traditional threat model by protecting workloads from untrusted infrastructure, utilizing hardware features like encrypted ..."
resource: "https://www.youtube.com/watch?v=-FxdzMt4Kzk"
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

Yoav Kaiser from Mirantis explains that confidential compute reverses the traditional threat model by protecting workloads from untrusted infrastructure, utilizing hardware features like encrypted memory VMs and attestation to verify system integrity.
He highlights that while confidential containers secure the guest VM, significant vulnerabilities remain in shared substrates, specifically the silicon (such as shared caches and physical buses) and the Kubernetes control plane, which are susceptible to side-channel attacks like TDX-Ray and cache-based data exfiltration.
Kaiser argues that attestation alone cannot prove the absence of malicious co-tenants or validate the full cluster topology, as shared components like etcd, CNI, and CSI create persistent attack surfaces even when data is encrypted.
To achieve true security, he advocates for a strict "one node, one control plane, one tenant" architecture, where the workload owner exclusively controls the entire stack to eliminate shared state and prevent structural side-channel exploits.
Ultimately, he concludes that topology defines the security policy, and any shared infrastructure component renders the environment vulnerable regardless of encryption strength.

# Main Points

|   # | Main point                                                                                                                                                                                  |
| --: | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | Confidential compute reverses the traditional threat model by protecting workloads from untrusted infrastructure operators, cloud service providers, and other tenants.                     |
|   2 | The technology relies on hypervisors creating encrypted memory VMs tied to specific CPUs and tenants, preventing host-level DMA access to VM memory.                                        |
|   3 | Attestation is a critical component that cryptographically verifies the expected state of a VM by comparing runtime hashes against reference values on an external trusted system.          |
|   4 | Full stack attestation is required to verify not just the workload VM, but also the underlying control plane and infrastructure components.                                                 |
|   5 | Kubernetes is not inherently a secure multi-tenant boundary, requiring specific architectural changes to prevent malicious co-tenancy on shared nodes.                                      |
|   6 | Runtime integrity cannot be proven from within the cluster; out-of-band mechanisms like AWS Nitro cards are necessary to verify the state of the runtime environment.                       |
|   7 | Shared silicon substrates, such as page caches and physical buses, remain vulnerable to side-channel attacks even when VM memory is fully encrypted.                                        |
|   8 | Specific attacks like TDX-ray and cache-based channels allow attackers to deduce confidential data, such as LLM prompts, by analyzing metadata and access patterns on shared hardware.      |
|   9 | Hypervisor vulnerabilities enable attacks where operators manipulate QEMU command lines or inject firmware configurations to overwrite private pages without breaking encryption.           |
|  10 | The Kubernetes control plane shares critical components like etcd, CNI, and CSI across all tenants, creating a significant attack surface that confidential compute alone does not address. |
|  11 | Proper multi-tenancy requires one node, one control plane, and one tenant to eliminate shared substrates that facilitate side-channel attacks.                                              |
|  12 | Software-based isolation on shared silicon, such as using vCluster or Kamaji, does not mitigate attacks on the underlying shared hardware substrate.                                        |
|  13 | Topology acts as the security policy; if resources are shared, they are vulnerable, and the workload owner must own the complete stack to ensure trust.                                     |
|  14 | Security verification must include identifying who is sharing resources with whom and ensuring that the verifier is an out-of-band, trusted entity.                                         |
|  15 | Structural gaps in shared infrastructure cannot be fixed by software patches alone and require reconfiguring the cluster topology or hardware isolation.                                    |

# Video

[![Video thumbnail](https://img.youtube.com/vi/-FxdzMt4Kzk/hqdefault.jpg)](https://www.youtube.com/watch?v=-FxdzMt4Kzk)

[Watch on YouTube](https://www.youtube.com/watch?v=-FxdzMt4Kzk)
