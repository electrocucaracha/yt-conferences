---
layout: default
title: "What Can Your AI Agents Actually Do? Cedar Analysis... Lucas Käldström, AWS & Chris Burns, Stacklok"
nav_order: 18
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "This presentation by Lucas and Chris Burns explores the complexities of Model Context Protocol (MCP) authentication and authorization, framing the challenge around three core questions: identifying..."
resource: "https://www.youtube.com/watch?v=7FEKwKnmxD0"
youtube_stats:
  view_count: 0
  like_count: 2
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

This presentation by Lucas and Chris Burns explores the complexities of Model Context Protocol (MCP) authentication and authorization, framing the challenge around three core questions: identifying the caller, enforcing permissions, and managing upstream identity.
Chris Burns explains that while static tokens are common, they lack user attribution, and effective security requires distinguishing between the Policy Decision Point (PDP) and Policy Enforcement Point (PEP), often utilizing external engines like Cedar, OPA, or OpenFGA for centralized control.
Lucas Burns introduces Cedar, a CNCF project that prioritizes fast, safe, and analyzable access control through formal verification, enabling advanced static analysis capabilities such as detecting policy equivalence, dead code, and privilege escalation risks.
The speakers demonstrate a live scenario using the Toolhive platform, where a misconfigured support bot inadvertently gained access to Kubernetes secrets due to overlapping group memberships, illustrating a data exfiltration vulnerability.
By applying the Cedar Woodpecker tool for static analysis, they identified this risk before deployment and proved that adding a specific deny policy eliminated the threat, highlighting the value of mathematical reasoning in securing complex, multi-layered MCP architectures.

# Main Points

|   # | Main point                                                                                                                                        |
| --: | ------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | Lucas and Chris Burns discuss static analysis and AI agent capabilities in the context of MCP authentication and authorization.                   |
|   2 | MCP authorization involves three distinct questions: identifying the caller, determining permissions, and managing upstream identity propagation. |
|   3 | Static tokens are common but fail to prove caller identity, allowing anyone with the token copy to access resources.                              |
|   4 | Remote MCP servers use OAuth as standard resource servers, where clients send tokens from an authorization server to validate requests.           |
|   5 | Tool-level user permissions are often left to individual implementations, leading to inconsistent security practices.                             |
|   6 | The Policy Decision Point (PDP) decides what a caller may do, while the Policy Enforcement Point (PEP) enforces that decision.                    |
|   7 | Many MCP ecosystems lack explicit authorization, relying solely on upstream services to restrict access, which is insecure.                       |
|   8 | Authorization can be enforced in the data path via server code or proxies, but this duplicates logic and scales poorly.                           |
|   9 | External PDPs like OPA, Cedar, or OpenFGA centralize decision logic, separating PDP and PEP for better scalability.                               |
|  10 | A PDP cannot block requests alone; a PEP is required to enforce the decision made by the PDP.                                                     |
|  11 | MCP servers often use their own service account identity for upstream calls, creating a union of permissions and losing user attribution.         |
|  12 | This model risks confused deputy vulnerabilities and prevents upstream services from distinguishing between users.                                |
|  13 | Per-user delegated auth and token exchange allow upstream services to see the real user identity and enforce specific permissions.                |
|  14 | Token exchange requires upstream support and trust in the exchanged token, which can be challenging across multiple identity providers.           |
|  15 | Question one (caller identity) sets the ceiling for security; without it, policy engines cannot distinguish users.                                |
|  16 | Access control engines must balance expressiveness with speed, safety, and analyzability.                                                         |
|  17 | Cedar is a CNCF authorization language that prioritizes fast, safe, and analyzable policies over pure expressiveness.                             |
|  18 | Cedar supports attribute-based, relation-based, and role-based access control and is formally verified using the Lean mathematical language.      |
|  19 | Analyzability allows reasoning about policies themselves, such as checking equivalence or detecting dead code.                                    |
|  20 | Cedar Analysis can generate exhaustive unit tests and prevent privilege escalation by comparing policies mathematically.                          |
|  21 | Automated reasoning using Satisfiability Modulo Theories (SMT) powers these policy analysis capabilities.                                         |
|  22 | Cedar Woodpecker is a tool that calculates permission intersections across systems to find attack paths and data exfiltration risks.              |
|  23 | Toolhive is an open-source MCP platform that uses Kubernetes operators and proxies to manage MCP servers with secure defaults.                    |
|  24 | Toolhive integrates Cedar policies for authorization and uses Dex for local identity testing.                                                     |
|  25 | A live demo showed a support bot accidentally accessing Kubernetes secrets due to overlapping group memberships in different policies.            |
|  26 | Cedar Woodpecker identified the data exfiltration risk by analyzing the combined policies before deployment.                                      |
|  27 | Adding a forbid policy to the support bot resolved the issue, and Woodpecker verified that exfiltration was no longer possible.                   |
|  28 | The talk emphasizes using generic, analyzable policy engines and running static analysis in CI to catch policy mismatches early.                  |

# Video

[![Video thumbnail](https://img.youtube.com/vi/7FEKwKnmxD0/hqdefault.jpg)](https://www.youtube.com/watch?v=7FEKwKnmxD0)

[Watch on YouTube](https://www.youtube.com/watch?v=7FEKwKnmxD0)
