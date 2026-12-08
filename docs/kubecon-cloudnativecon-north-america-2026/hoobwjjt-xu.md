---
layout: default
title: "Welcome to the Vulnpocalypse! - Liz Rice, Adrian Mouat, Hannah Foxwell & Andrew Martin"
nav_order: 54
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: 'The panel, titled "The Von Pocalypse," addresses the unprecedented surge in vulnerabilities driven by large language models, which are now discovering and exploiting software flaws at machine speed.'
resource: "https://www.youtube.com/watch?v=HOoBWjjT-xU"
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

The panel, titled "The Von Pocalypse," addresses the unprecedented surge in vulnerabilities driven by large language models, which are now discovering and exploiting software flaws at machine speed.
With forecasts predicting over 65,000 CVEs in 2026 and NIST struggling to keep up with data enrichment, traditional security triage methods are becoming obsolete.
Panelists from Isovalent, Chainguard, Bimp, and Control Plane discuss the resulting "noise" of false positives and the critical need for organizations to shift from reactive scanning to proactive, automated defense strategies.
Key recommendations include adopting platform engineering approaches, implementing secure CI/CD pipelines with cryptographic attestations, and utilizing runtime security tools like eBPF to bridge the gap between patching cycles.
The discussion highlights a contradictory reality where delaying updates to avoid supply chain attacks conflicts with the need for rapid patching, suggesting that organizations must rely on defense in depth and collective efforts like upstreaming fixes to manage this new security landscape.
Ultimately, the consensus is that security teams must automate their responses to match the speed of AI-driven threats, hire more junior talent to sustain operations, and accept that the current volume of vulnerabilities will likely worsen before improving.

# Main Points

|   # | Main point                                                                                                                                      |
| --: | ----------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | Large language models have significantly increased the volume of discovered vulnerabilities, overwhelming NIST's ability to enrich CVE data.    |
|   2 | IBM and Red Hat have invested five billion dollars to secure the open source software they rely on.                                             |
|   3 | The Linux Foundation has established a team to act as a maintainer of last resort for open source projects facing high CVE volumes.             |
|   4 | Forecasts predict over 65,000 CVEs will be discovered and patched in 2026, rendering previous security strategies obsolete.                     |
|   5 | AI models often over-classify vulnerability severity, creating an echo chamber of noise that complicates triage for security teams.             |
|   6 | While most AI-generated vulnerability reports are low-impact, critical CVEs are hidden within the noise, requiring timely remediation.          |
|   7 | Banks and large organizations are responding by hiring fractional CISOs and bolstering security teams to address the crisis.                    |
|   8 | Successful security teams adopt a platform engineering approach and act as educators to increase organizational security awareness.             |
|   9 | Secure CI/CD pipelines are essential for rapid patch deployment and supply chain attestation using cryptographic metadata.                      |
|  10 | Organizations must maintain an accurate asset graph of dependencies to quickly locate and remediate vulnerable components.                      |
|  11 | Vulnerability scanning should evolve from identifying specific CVEs to measuring how out-of-date software versions are.                         |
|  12 | Maintaining a bill of materials or ledger of installed components allows for precise tracking without constant scanning.                        |
|  13 | Parallel build infrastructure and reproducible builds help defend against supply chain attacks by comparing output hashes.                      |
|  14 | Enterprise open source models that rely on backporting fixes are problematic because not all fixes are backported or have CVEs.                 |
|  15 | Organizations may be forced to move to the latest software versions, requiring AI assistance to manage breaking changes and migrations.         |
|  16 | There is a contradiction between delaying updates to avoid supply chain attacks and updating quickly to prevent zero-day exploits.              |
|  17 | Runtime security tooling and eBPF-based mitigations provide defense in depth to bridge the gap while patches are deployed.                      |
|  18 | The current CVE system is broken, and counting exposed CVEs is no longer a valid metric for security success.                                   |
|  19 | Context is critical for triage, as a critical CVE in a low-risk internal application matters less than a medium CVE in a regulated environment. |
|  20 | AI models can hallucinate and fail to read documentation, causing unnecessary noise and burden for core maintainers.                            |
|  21 | Adversaries have access to the same AI technologies used for defense, necessitating proactive security measures.                                |
|  22 | Developer enablement requires shared languages like VEX and automation to cut through vulnerability noise.                                      |
|  23 | AI agents can handle security toil alongside development tasks, increasing throughput without sacrificing developer focus.                      |
|  24 | Security teams must automate responses because exploitation and discovery are happening at machine speed.                                       |
|  25 | Organizations should hire more junior security engineers to prevent a future shortage of skilled professionals.                                 |

# Video

[![Video thumbnail](https://img.youtube.com/vi/HOoBWjjT-xU/hqdefault.jpg)](https://www.youtube.com/watch?v=HOoBWjjT-xU)

[Watch on YouTube](https://www.youtube.com/watch?v=HOoBWjjT-xU)
