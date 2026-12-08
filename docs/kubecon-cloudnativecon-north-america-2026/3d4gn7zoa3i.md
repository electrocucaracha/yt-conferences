---
layout: default
title: "Five Stages of Kubernetes Security Grief - Ann Wallace, Girls Gone Wildwood & Kavitha Daula, Edera"
nav_order: 156
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: 'In a presentation titled "The Five Stages of Kubernetes Grief," Ann Wallace and Kavi explore the security challenges inherent in Kubernetes environments, framing the journey through denial, anger, ...'
resource: "https://www.youtube.com/watch?v=3d4Gn7zoA3I"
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

In a presentation titled "The Five Stages of Kubernetes Grief," Ann Wallace and Kavi explore the security challenges inherent in Kubernetes environments, framing the journey through denial, anger, bargaining, depression, and acceptance.
They argue that while namespaces provide organizational structure, they do not offer true security isolation because all containers share the same Linux kernel, a fact that renders standard policies like Pod Security Standards insufficient against kernel-level vulnerabilities.
To illustrate this, the speakers analyze specific CVEs, such as CVE-2022-0492 and the infamous runc escape (CVE-2019-5736), demonstrating how attackers can exploit shared kernel resources to gain root access on the host despite namespace boundaries.
The core message is that relying solely on YAML-based policies and admission controllers is a form of "bargaining" that fails to address the fundamental architectural flaw of shared kernel access.
Ultimately, the speakers advocate for "acceptance" of this limitation, suggesting that organizations must move beyond traditional Kubernetes isolation by adopting hypervisor-based solutions that provide each workload with its own guest kernel, thereby creating a genuine security boundary that prevents a single vulnerability from compromising the entire host.

# Main Points

|   # | Main point                                                                                                                        |
| --: | --------------------------------------------------------------------------------------------------------------------------------- |
|   1 | The presentation outlines five stages of Kubernetes security grief: denial, anger, bargaining, depression, and acceptance.        |
|   2 | Denial involves assuming namespace isolation provides sufficient security boundaries for tenant separation.                       |
|   3 | Anger arises when container security issues escalate into kernel-level problems due to shared Linux kernels.                      |
|   4 | Bargaining occurs when teams attempt to solve architectural gaps by adding more policy layers like Pod Security Standards or OPA. |
|   5 | Depression hits during incident response when CVEs expose vulnerabilities that policies cannot fix.                               |
|   6 | Acceptance involves recognizing that Kubernetes namespaces are not true security boundaries against kernel exploits.              |
|   7 | CVE-2022-0492 demonstrated a container escape by modifying release_agent to execute code as root on the host.                     |
|   8 | CVE-2023-32233 showed a use-after-free vulnerability in netfilter allowing privilege escalation via batch operations.             |
|   9 | CVE-2019-5736, the runc escape, allowed attackers to overwrite the runc binary with malicious code.                               |
|  10 | CVE-2024-21626, known as Leaky Vessel, exploited leaked file descriptors to access the host filesystem.                           |
|  11 | Shared kernel access means vulnerabilities in one workload can compromise others regardless of namespace configuration.           |
|  12 | Real workload isolation requires changing the isolation boundary by using a hypervisor to provide separate guest kernels.         |
|  13 | Security policies and YAML configurations remain necessary but cannot replace the need for hardware-level isolation.              |
|  14 | Acceptance shifts the focus from patching vulnerabilities to designing around the actual security boundary.                       |
|  15 | Isolation is an architectural decision rather than a compliance checkbox.                                                         |
|  16 | Idara builds secure container isolation using hypervisor technology to mitigate shared kernel risks.                              |
|  17 | Alternative approaches like Kata Containers require significant resources to maintain and support.                                |
|  18 | Supporting non-Linux kernels or alternative hypervisors like SE L4RE involves substantial engineering effort.                     |
|  19 | Teams should evaluate whether to build their own isolation stack or use specialized providers.                                    |
|  20 | The speakers encourage organizations to assess their current stage of Kubernetes security grief.                                  |

# Video

[![Video thumbnail](https://img.youtube.com/vi/3d4Gn7zoA3I/hqdefault.jpg)](https://www.youtube.com/watch?v=3d4Gn7zoA3I)

[Watch on YouTube](https://www.youtube.com/watch?v=3d4Gn7zoA3I)
