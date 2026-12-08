---
layout: default
title: "LTS, EOL, CVEs: Solutions for Stress-Inducing... Bridget Kromhout & Lachlan Evenson, Microsoft"
nav_order: 234
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Lachlan Evenson and Bridget Kromhout from Microsoft discuss the complexities of managing open source software in production, focusing on Long-Term Support (LTS), End-of-Life (EOL) transitions, and ..."
resource: "https://www.youtube.com/watch?v=x_A8Zzw_A_A"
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

Lachlan Evenson and Bridget Kromhout from Microsoft discuss the complexities of managing open source software in production, focusing on Long-Term Support (LTS), End-of-Life (EOL) transitions, and Common Vulnerabilities and Exposures (CVEs).
They explain that while LTS was initially resisted by some as contrary to cloud-native agility, it has evolved to address the real pain point of breaking changes in point releases, thereby reducing upgrade stress and improving system resilience.
The speakers caution against the pitfalls of forking code, noting that while AI has lowered the cost of code generation, it does not eliminate the high cost of community support and maintenance, which is essential for long-term security and stability.
They emphasize that chasing a "CVE zero" status is often a futile race, advocating instead for context-aware security assessments and responsible disclosure practices that respect the trust-based nature of open source communities.
Finally, they urge organizations to actively engage with upstream projects, utilize tools like OpenSSF and Alpha Omega for patching, and make proactive decisions about their software lifecycle to avoid being forced into disruptive, last-minute upgrades.

# Main Points

|   # | Main point                                                                                                                                                                                                             |
| --: | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | Lachlan Evenson and Bridget Kromhout from Microsoft discuss the challenges of managing Long-Term Support (LTS), End-of-Life (EOL) software, and Common Vulnerabilities and Exposures (CVEs) in open source ecosystems. |
|   2 | Lachlan initially resisted LTS as a cloud-native purist but changed his view after recognizing that frequent breaking changes in point releases caused significant upgrade stress for users.                           |
|   3 | Kubernetes LTS was developed to improve upgrade resiliency and reduce breaking changes, allowing users to declare supported API versions rather than forcing constant upgrades.                                        |
|   4 | Even with LTS, version rollouts across cloud provider regions are not instantaneous due to deployment times, meaning specific patch versions may not be available everywhere simultaneously.                           |
|   5 | Hyperscalers often initiate upgrades on behalf of customers to mitigate security risks and prevent the accumulation of unpatched, insecure clusters that pose larger systemic threats.                                 |
|   6 | Software projects go EOL for various reasons, including strategic partnerships (e.g., Open Service Mesh and Istio) or lack of maintainers (e.g., Ingress Nginx), which requires users to plan migration pathways.      |
|   7 | The community often rallies to create alternatives or new standards like Gateway API when a project reaches EOL, providing users with viable upgrade paths and feature replacements.                                   |
|   8 | Forking open source projects is often an easy initial choice but creates long-term maintenance burdens, isolates teams from upstream community support, and leaves them vulnerable to unpatched security issues.       |
|   9 | Soft forking with the intent to upstream changes is preferred, as demonstrated by Azure’s successful contribution to etcd, which resulted in team members becoming upstream maintainers.                               |
|  10 | The pursuit of "CVE zero" is often a trap because the rate of new vulnerabilities is rising, and patching every single issue can conflict with maintaining software stability and operational continuity.              |
|  11 | Standards like OpenVEX help determine if a vulnerability is actually exploitable in a specific context, preventing unnecessary panic and resource waste on irrelevant patches.                                         |
|  12 | Responsible disclosure and embargo processes rely on trust and collaboration within the community; jumping embargoes can have negative consequences for customers and the broader ecosystem.                           |
|  13 | AI has lowered the cost of code generation, making clean-room rewrites or forks seem easier, but the cost of community support and maintenance remains the critical factor for long-term sustainability.               |
|  14 | Tools like Dolt and Copacetic can help maintainers and consumers patch vulnerabilities when upstream patches are unavailable, increasing accountability and security posture.                                          |
|  15 | Open source remains crucial for innovation, and individuals remain accountable for changes merged into codebases, even when AI tools are used to generate the code.                                                    |
|  16 | Organizations should engage with stakeholders to determine acceptable upgrade windows and leverage community resources like Alpha Omega, OpenSSF, and the GitHub Secure Open Source Fund for support.                  |
|  17 | Proactive decision-making regarding infrastructure upgrades and community participation is essential to avoid being forced into disruptive changes at inconvenient times.                                              |

# Video

[![Video thumbnail](https://img.youtube.com/vi/x_A8Zzw_A_A/hqdefault.jpg)](https://www.youtube.com/watch?v=x_A8Zzw_A_A)

[Watch on YouTube](https://www.youtube.com/watch?v=x_A8Zzw_A_A)
