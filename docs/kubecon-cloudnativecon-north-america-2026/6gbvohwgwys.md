---
layout: default
title: "OpenFGA: Fine-Grained Authorization for Apps, APIs, and Agents - Will Vedder, Auth0"
nav_order: 143
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Will, a software engineer and OpenFGA maintainer, presents OpenFGA as a centralized, fine-grained authorization decision engine designed to address the challenges of decentralized permissioning, po..."
resource: "https://www.youtube.com/watch?v=6gBvoHwGWys"
youtube_stats:
  view_count: 115
  like_count: 1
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

Will, a software engineer and OpenFGA maintainer, presents OpenFGA as a centralized, fine-grained authorization decision engine designed to address the challenges of decentralized permissioning, policy expression, and AI agent security.
Inspired by Google’s Zanzibar design and incubated by CNCF, OpenFGA primarily utilizes Relationship-Based Access Control (ReBAC) to manage complex object relationships, while also supporting Role-Based (RBAC) and Attribute-Based (ABAC) access control through its flexible model.
The system operates on a graph reachability principle, where authorization models define the schema and tuples store the data, allowing for highly expressive policies that can be audited and modified without coordinated service redeploys.
A key feature highlighted is "dynamic conditions," which enables real-time, context-aware authorization for AI agents by attaching CEL expressions directly to tuples, thereby supporting dynamic requirements like session-specific limits or environment restrictions without altering the core model.
The talk concludes by emphasizing OpenFGA’s flexibility in integrating with various architectures, such as MCP gateways, and its ability to blend the strengths of different access control paradigms to meet modern application needs.

# Main Points

|   # | Main point                                                                                                                                        |
| --: | ------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | OpenFGA is a fine-grained authorization engine for apps, APIs, and agents, inspired by Google Zanzibar and incubated by CNCF.                     |
|   2 | Decentralized authorization logic across services leads to policy drift, lack of audit trails, and difficult coordinated deploys.                 |
|   3 | Centralized authorization provides a single source of truth, enabling auditable decisions and policy changes without service redeploys.           |
|   4 | Fine-grained permissions allow specific user-to-resource access and native inheritance, unlike coarse-grained role-based approaches.              |
|   5 | Role-Based Access Control (RBAC) is simple but suffers from role explosion; Attribute-Based Access Control (ABAC) is flexible but hard to audit.  |
|   6 | Relationship-Based Access Control (ReBAC) determines access via object relationships, offering fine-grained control and simple reverse lookups.   |
|   7 | OpenFGA uses an authorization model written in a domain-specific language to define access control policies and logical operators.                |
|   8 | Tuples are data points representing object-relation-subject relationships that inform authorization decisions alongside the model.                |
|   9 | OpenFGA functions as a graph reachability problem where access is granted if nodes are connected through defined relations.                       |
|  10 | The Check API answers specific access questions, while List Objects API enables reverse lookups to find accessible objects or users.              |
|  11 | Conditions extend OpenFGA with ABAC capabilities using CEL expressions for context-aware decisions like time-based or IP-based rules.             |
|  12 | AI agents are treated as first-class principals, often authorized via MCP gateways that consult OpenFGA before forwarding requests.               |
|  13 | Dynamic conditions attach CEL expressions directly to tuples rather than the model, allowing per-session or per-task rules without model changes. |
|  14 | Authorizing agents requires checking both the agent's permissions and the underlying user's permissions to ensure proper delegation.              |
|  15 | OpenFGA integrates flexibly into architectures, with MCP gateways being the most common enforcement point for agent authorization.                |
|  16 | Granularity should match domain needs, as excessive depth or fan-out can increase latency and developer friction.                                 |
|  17 | The project offers SDKs, CLIs, Helm charts, a playground, and numerous sample implementations for various industries.                             |

# Video

[![Video thumbnail](https://img.youtube.com/vi/6gBvoHwGWys/hqdefault.jpg)](https://www.youtube.com/watch?v=6gBvoHwGWys)

[Watch on YouTube](https://www.youtube.com/watch?v=6gBvoHwGWys)
