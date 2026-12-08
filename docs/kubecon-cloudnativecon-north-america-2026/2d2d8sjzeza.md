---
layout: default
title: "AI Found a 0-Day in Metal3. What Happens Next? - Tuomo Tanskanen, Ericsson Software Technology"
nav_order: 252
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Tom Danskanen, a principal security developer at Ericsson, presents a detailed overview of the vulnerability management process for Metal Cube, highlighting the critical timeline from disclosure to..."
resource: "https://www.youtube.com/watch?v=2D2d8SJzeZA"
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

Tom Danskanen, a principal security developer at Ericsson, presents a detailed overview of the vulnerability management process for Metal Cube, highlighting the critical timeline from disclosure to remediation.
He explains that while AI-driven discovery pipelines have accelerated the identification of security issues, the actual triage, fixing, and coordinated release of patches remain the most time-consuming and complex phases.
Danskanen emphasizes that the severity and relevance of a vulnerability are highly dependent on specific deployment configurations, such as multi-tenancy models and hardware specifics, meaning that not all reported issues pose an immediate risk to every user.
The talk also addresses the challenges of managing upstream dependencies like OpenStack Ironic, where fixes must be carefully analyzed to determine their applicability to Metal Cube’s specific containerized deployment.
Finally, he advises users to maintain short upgrade cycles, strictly follow hardening guides, and understand their specific configuration to effectively mitigate security risks, while noting that enterprise environments often face significant delays in propagating fixes through the dependency chain.

# Main Points

|   # | Main point                                                                                                                                                                                             |
| --: | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
|   1 | Tom Danskanen, a principal security developer at Ericsson, presented on Metal Cube vulnerability management, triage, and release processes.                                                            |
|   2 | The standard vulnerability disclosure process requires acknowledging reports within seven days and fixing them within 90 days to avoid public release by the reporter.                                 |
|   3 | Metal Cube components include controllers, Cluster API provider, bare metal operator, IP address manager, and Ironic, with hardware complexity adding security challenges.                             |
|   4 | AI-generated vulnerability reports are increasingly common and convincing, requiring rigorous triage to distinguish real issues from false positives or overhyped severities.                          |
|   5 | Triaging involves verifying if an issue is real, located in the repository, reachable by attackers, and assessing its actual severity, as AI often overestimates risk.                                 |
|   6 | Recent triage results showed 220 findings, with 80 being duplicates or invalid, 31 hardening issues, 22 plain bugs, and 9 by-design risks.                                                             |
|   7 | Low and medium severity vulnerabilities are fixed in public to leverage CI testing, while high and critical issues require private coordination and embargoed fixes.                                   |
|   8 | Backporting fixes to older branches can be impossible if the code did not exist in those versions, and bundling multiple issues in one advisory prevents proper CVE assignment.                        |
|   9 | Upstream dependencies like OpenStack Ironic introduce vulnerabilities that flow into Metal Cube, but not all advisories apply due to different deployment configurations.                              |
|  10 | The ecosystem involves a symbiotic relationship where Metal Cube, Cluster API, and OpenStack maintainers consume and report to each other, affecting commercial products like OpenShift.               |
|  11 | Fix propagation through the dependency ladder can take months, with enterprise maintenance windows often occurring only every six months, delaying security updates.                                   |
|  12 | Users should run supported releases, follow hardening guides, and analyze their specific configuration to determine if an advisory actually affects their deployment.                                  |
|  13 | Multi-tenancy and role isolation are the primary vulnerability types, similar to local privilege escalations, while Kubernetes operators with cluster-wide RBAC pose significant risks if compromised. |
|  14 | New features like host claims are designed with multi-tenancy in mind to address past isolation issues, and the team is streamlining internal reporting and advisory analysis processes.               |
|  15 | Key takeaways include shortening upgrade cycles, recognizing that advisories depend on configuration, and asking vendors about their fix adoption speed.                                               |
|  16 | Metal Cube follows the Kubernetes release cycle with minor releases every four months, monthly patch releases, and out-of-band releases for critical issues.                                           |

# Video

[![Video thumbnail](https://img.youtube.com/vi/2D2d8SJzeZA/hqdefault.jpg)](https://www.youtube.com/watch?v=2D2d8SJzeZA)

[Watch on YouTube](https://www.youtube.com/watch?v=2D2d8SJzeZA)
