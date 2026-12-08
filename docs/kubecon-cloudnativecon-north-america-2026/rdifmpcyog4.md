---
layout: default
title: "Integrating Envoy AI Gateway and Kyverno Authz... Jim Bugwadia, Nirmata & Deepak Goel, Nutanix Inc"
nav_order: 221
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "This presentation at KyvernoCon explores the integration of Agent Router, formerly known as Envoy AI Proxy, with Kyverno to enhance AI agent governance in enterprise environments."
resource: "https://www.youtube.com/watch?v=RdiFmPCYOg4"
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

This presentation at KyvernoCon explores the integration of Agent Router, formerly known as Envoy AI Proxy, with Kyverno to enhance AI agent governance in enterprise environments.
Deepak Goel explains that as AI usage scales from simple chatbots to complex multi-agent systems, organizations require a central layer for routing, security, observability, and cost management, which Agent Router provides by abstracting model and tool selection.
Jim then details how Kyverno extends this capability by leveraging Envoy’s external authorization and processing plugins to enforce policy-as-code, allowing for advanced validation of both requests and responses to mitigate risks like prompt injection.
The live demo illustrates this by using Kyverno to check Kubernetes RBAC permissions in real-time, successfully blocking unauthorized MCP tool calls for a user and permitting them only after the appropriate role bindings are added.
This approach eliminates the need to reimplement permissioning systems at the AI layer, instead relying on existing infrastructure identities and providing built-in reporting for compliance audits.

# Main Points

|   # | Main point                                                                                                                                                                                                          |
| --: | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | Agent Router, formerly Envoy AI Proxy, is a sub-project of Kyverno that provides a governance layer between AI agents and models or tools.                                                                          |
|   2 | Enterprise-scale AI usage requires regulation for routing, security, observability, cost management, and token usage across multiple agents, models, and users.                                                     |
|   3 | Agent Router leverages Envoy's pluggability to add agent-specific intelligence, offering a single endpoint for MCP servers and model routing to simplify harness integration.                                       |
|   4 | Key capabilities of Agent Router include policy enforcement, access control, resilience through call recovery, rate limiting, and budget oversight.                                                                 |
|   5 | Kyverno acts as a governance engine that extends Agent Router with policy-as-code, supporting validating, mutating, generating, cleanup, and image verification policies.                                           |
|   6 | Effective governance requires not just policy enforcement but also exception management and reporting to build a complete compliance framework.                                                                     |
|   7 | Agent Router integrates with Kyverno via Envoy's external authz and external proc plugins, allowing validation of both requests and responses to detect issues like prompt injection.                               |
|   8 | While Agent Router includes built-in features like JWT authentication and basic CEL checks, Kyverno adds advanced capabilities such as external policy integration, standardized reporting, and exception handling. |
|   9 | A demonstrated use case involves an SRE agent accessing Kubernetes APIs, where Kyverno enforces permissions by checking existing RBAC roles rather than reimplementing a new permission system.                     |
|  10 | In the live demo, user Alice was blocked from accessing specific namespaces or scaling deployments until the appropriate Kubernetes RBAC permissions were granted.                                                  |
|  11 | Kyverno generates policy reports that document blocked actions, which can be used for compliance audits and integrated into upstream systems.                                                                       |
|  12 | The underlying policy uses Subject Access Review calls to verify user permissions against the Kubernetes API server in real-time.                                                                                   |
|  13 | The integration allows for break-glass scenarios and centralized management of model access through enterprise systems.                                                                                             |
|  14 | Non-human identities, such as service accounts or bots, can also be governed using the same Kyverno and Agent Router framework by attaching permissions to those identities.                                        |
|  15 | The solution is available in the Kyverno OIDC repository, with further resources and sample policies provided at kyverno.io.                                                                                        |

# Video

[![Video thumbnail](https://img.youtube.com/vi/RdiFmPCYOg4/hqdefault.jpg)](https://www.youtube.com/watch?v=RdiFmPCYOg4)

[Watch on YouTube](https://www.youtube.com/watch?v=RdiFmPCYOg4)
