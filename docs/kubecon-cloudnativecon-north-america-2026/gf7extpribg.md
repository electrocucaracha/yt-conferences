---
layout: default
title: "One Platform for AuthN and AuthZ: Keycloak Meets AuthZEN - Yoshiyuki Tabata, Hitachi, Ltd."
nav_order: 245
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: Yoshi Kitabata from Hitachi presents a session on integrating Keycloak with OAuth 2.0 Authorization (AuthZ) to create a unified platform for both authentication and authorization.
resource: "https://www.youtube.com/watch?v=Gf7extprIbg"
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

Yoshi Kitabata from Hitachi presents a session on integrating Keycloak with OAuth 2.0 Authorization (AuthZ) to create a unified platform for both authentication and authorization.
He explains that authorization consists of two distinct components: delegation, which grants limited authority, and access control, which enforces specific permissions, noting that AI agents increase the complexity of managing these dynamic interactions.
The talk details how the OAuth 2.0 AuthZ standard standardizes the interface between Policy Enforcement Points (PEPs) and Policy Decision Points (PDPs), allowing for consistent authorization decisions without relying on product-specific APIs.
Kitabata demonstrates that Keycloak, starting with version 26.7, can act as both an OAuth authorization server and a PDP, eliminating the need for separate policy engines and reducing synchronization costs by using a single source of identity data.
A live demo using an MCP scenario illustrates this architecture, showing how Envoy acts as the PEP to enforce decisions from Keycloak, successfully allowing or denying tool access based on user roles and attributes without requiring token re-issuance.
The session concludes by emphasizing that while separate policy engines offer flexibility, a single-platform approach significantly simplifies architecture and management for organizations where Keycloak’s capabilities meet their requirements.

# Main Points

|   # | Main point                                                                                                                       |
| --: | -------------------------------------------------------------------------------------------------------------------------------- |
|   1 | Yoshi Kitabata from Hitachi presented a session on Keycloak and OAuth 2.0 Authorization (AuthZ).                                 |
|   2 | Keycloak recently added support for OAuth 2.0 AuthZ, allowing it to act as a standard-based authorization platform.              |
|   3 | Authorization consists of two parts: delegation (granting limited authority) and access control (deciding if access is allowed). |
|   4 | Delegation is exemplified by OAuth, while access control functions like a gatekeeper checking requests.                          |
|   5 | Effective authorization requires both proper delegation limits and effective access control enforcement.                         |
|   6 | AI agents increase the importance of authorization due to dynamic tool discovery and interactions.                               |
|   7 | OAuth 2.0 AuthZ standardizes the interface between the Policy Enforcement Point (PEP) and Policy Decision Point (PDP).           |
|   8 | The PEP enforces decisions, while the PDP evaluates policies, separating logic from application code.                            |
|   9 | The Access Evaluation API asks if a subject can perform an action on a resource.                                                 |
|  10 | Additional APIs include Access Evaluations for multiple requests and Search APIs for subjects, resources, or actions.            |
|  11 | Agentic authorization work includes mapping MCP requests to authorization requests and handling approval flows.                  |
|  12 | Keycloak is an open-source identity and access management platform and a CNCF incubating project.                                |
|  13 | Starting with Keycloak 26.7, there is experimental support for the OpenID Authorization API 1.0.                                 |
|  14 | Keycloak can expose authentication evaluation APIs and act as a PDP.                                                             |
|  15 | Using one platform for authentication and authorization reduces integration costs and data synchronization needs.                |
|  16 | In the demo architecture, Keycloak acts as both the OAuth authorization server and the PDP.                                      |
|  17 | Envoy acts as the PEP in front of the MCP server, validating tokens and requesting authorization decisions.                      |
|  18 | The demo used MCP Inspector as the client and an MCP server providing read file and delete file tools.                           |
|  19 | Policies in Keycloak included a user policy for Alice and a role policy for the candidate role.                                  |
|  20 | Permissions connected resources and scopes with policies to define allowed actions.                                              |
|  21 | Alice initially lacked the candidate role, so the delete file action was denied by the PDP.                                      |
|  22 | After assigning the candidate role to Alice in Keycloak, the delete file action was permitted.                                   |
|  23 | The same access token was used for both denied and permitted requests, showing real-time policy evaluation.                      |
|  24 | This demonstrates that authorization state changes in Keycloak do not require token re-issuance.                                 |
|  25 | Separate policy engines like OpenFGA are valid but introduce system boundaries and synchronization costs.                        |
|  26 | A single platform simplifies architecture when it meets requirements for both authentication and authorization.                  |
|  27 | Agent-based access control can be configured using client-based or client attribute-based policies in Keycloak.                  |
|  28 | Mapping MCP requests to authorization requests can follow Cozy or Cozy MCP standards for consistency.                            |

# Video

[![Video thumbnail](https://img.youtube.com/vi/Gf7extprIbg/hqdefault.jpg)](https://www.youtube.com/watch?v=Gf7extprIbg)

[Watch on YouTube](https://www.youtube.com/watch?v=Gf7extprIbg)
