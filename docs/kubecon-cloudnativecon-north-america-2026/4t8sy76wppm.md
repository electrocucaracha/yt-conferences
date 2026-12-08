---
layout: default
title: "Least-Privilege by Default: Standardizing Identity-Aware AI Agent... Masato Kozuka, Hitachi, Ltd."
nav_order: 118
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "This presentation by Sadok Kozuka from Hitachi outlines a platform engineering approach to implementing least privilege for AI agents, addressing the security risks of non-deterministic agent behav..."
resource: "https://www.youtube.com/watch?v=4T8Sy76WppM"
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

This presentation by Sadok Kozuka from Hitachi outlines a platform engineering approach to implementing least privilege for AI agents, addressing the security risks of non-deterministic agent behavior and inconsistent team-level security practices.
The core strategy involves enforcing a "golden path" where every agent call is validated against three pillars: verifying the user identity via OAuth 2.0 token exchange, attesting the agent’s identity using SPIFFE to prevent confused deputy attacks, and applying strict policy checks that restrict actions to what both the user and the agent are explicitly permitted to do.
To standardize this, the platform integrates Keycloak for authorization and Backstage for templating, ensuring that security controls like audience checks and policy enforcement are built into the infrastructure rather than left to individual teams.
Teams are required only to declare their agent’s name and target servers, while server owners approve these requests, thereby centralizing security logic and eliminating the need for static keys or custom token validation code.
A live demonstration confirms that this architecture successfully blocks prompt injection attacks, such as an agent attempting to access payroll data, by denying token issuance for unapproved targets and enforcing policy limits at the MCP server level.

# Main Points

|   # | Main point                                                                                                     |
| --: | -------------------------------------------------------------------------------------------------------------- |
|   1 | The talk presents a security model for enforcing least privilege on AI agents acting on behalf of users.       |
|   2 | Agent behavior is non-deterministic and susceptible to prompt injection, making broad access dangerous.        |
|   3 | Current team-specific approaches to agent security lead to platform sprawl and inconsistent protection.        |
|   4 | The proposed solution is "least privilege by default," enforced by a shared platform layer.                    |
|   5 | Pillar one requires the token to carry the user identity in the sub claim on every call.                       |
|   6 | The client credentials grant is disabled to prevent agents from acting as their own authority.                 |
|   7 | Pillar two uses SPIFFE attestation to verify the agent's identity via its Kubernetes pod attributes.           |
|   8 | Static keys are replaced with short-lived attested identities to prevent credential theft.                     |
|   9 | Pillar three enforces that actions are allowed only if both the user and the agent have permission.            |
|  10 | Layer one of pillar three restricts token issuance to approved targets only.                                   |
|  11 | Layer two of pillar three runs policy checks on both user and agent attributes at the MCP server.              |
|  12 | The platform enforces rules through Keycloak for token issuance and Spire for identity attestation.            |
|  13 | Backstage templates provide the default middleware and sidecar code for teams to use.                          |
|  14 | Teams only need to declare agent names and target servers, which owners then approve.                          |
|  15 | Broad declarations are split into individual requests to prevent central approval bottlenecks.                 |
|  16 | The demo shows an agent successfully reviewing expenses but failing to access payroll due to lack of approval. |
|  17 | Off-the-shelf SaaS products can be secured by placing an ingress gateway with policy checks in front of them.  |
|  18 | User roles and agent clearances are defined in the authorization server and organization management layers.    |
|  19 | The platform standardizes security so teams do not need to build custom privilege controls.                    |

# Video

[![Video thumbnail](https://img.youtube.com/vi/4T8Sy76WppM/hqdefault.jpg)](https://www.youtube.com/watch?v=4T8Sy76WppM)

[Watch on YouTube](https://www.youtube.com/watch?v=4T8Sy76WppM)
