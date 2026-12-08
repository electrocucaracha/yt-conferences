---
layout: default
title: "Governing and Scaling Agents in Heterogeneous... Antonio Ojea, Google & Tomás Tormo, Nearform Ltd"
nav_order: 101
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "At QCon, Antonio Gea and Tomas Tormo presented AgentMesh, a solution designed to govern and scale AI agents across heterogeneous environments such as Kubernetes clusters, laptops, and VMs."
resource: "https://www.youtube.com/watch?v=wB5-lqrDCbw"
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

At QCon, Antonio Gea and Tomas Tormo presented AgentMesh, a solution designed to govern and scale AI agents across heterogeneous environments such as Kubernetes clusters, laptops, and VMs.
Addressing the limitations of traditional VPNs and the complexity of managing diverse agentic workflows, the project utilizes the Libp2p protocol and Kademlia distributed hash tables to create a secure, peer-to-peer data plane with cryptographic identities.
For policy enforcement, AgentMesh employs Biscuit tokens, which are cryptographically signed and allow for offline, attenuated permission delegation, ensuring that agents can only access resources that comply with specific regional or organizational constraints.
The speakers demonstrated a hospital scenario where a clinician’s AI assistant successfully routed clinical data to an EU-based diagnoser agent while blocking a faster US-based agent due to strict egress rules, proving that the mesh enforces security policies without requiring shared secrets or hardcoded services.
Additionally, the system supports dynamic service discovery and real-time revocation of node access, enabling secure collaboration between agents and devices like patient phones while maintaining sovereignty and compliance with regulations such as EU data residency laws.

# Main Points

|   # | Main point                                                                                                                                                   |
| --: | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
|   1 | AgentMesh is a project designed to connect AI agents across heterogeneous environments, including Kubernetes clusters, laptops, and VMs.                     |
|   2 | The solution addresses the challenge of running agentic workflows in highly regulated environments where existing platforms cannot be easily replaced.       |
|   3 | AgentMesh requires a flexible deployment model that can function as an SDK, sidecar, or gateway to integrate with existing infrastructure.                   |
|   4 | Traditional VPNs are insufficient for agent connectivity due to IPAM constraints, lack of visibility, and security risks from compromised agents.            |
|   5 | The data plane utilizes the Libp2p protocol and Kademlia distributed hash tables to provide secure peer-to-peer connectivity and service discovery.          |
|   6 | Each node in the mesh possesses a cryptographic identity and uses TLS for secure communication between peers.                                                |
|   7 | Policy enforcement uses Biscuit tokens, which are cryptographically signed and based on the Datalog language for expressing complex rules.                   |
|   8 | Biscuits allow for permission attenuation, enabling nodes to delegate and narrow down permissions for sub-agents or specific tasks.                          |
|   9 | Policies are applied offline, meaning the control plane is not required for every transaction once the token is issued to the node.                          |
|  10 | Regional compliance, such as EU data sovereignty, is enforced through node labels and egress floors that restrict traffic to specific regions.               |
|  11 | The architecture consists of a central control plane for policy minting, routers for network topology, and nodes or SDKs for agent execution.                |
|  12 | A single binary aggregates the control plane, router, and console to simplify network management and rapid deployment.                                       |
|  13 | In a hospital demo, the mesh prevented a clinician's node from connecting to a US-based diagnoser agent due to EU-only egress restrictions.                  |
|  14 | The system enforced role-based access control, where a reporter agent refused connections from nodes not labeled as diagnosticians.                          |
|  15 | Agents discovered each other and collaborated via the A2A protocol without sharing secrets or relying on hardcoded service endpoints.                        |
|  16 | The control plane can revoke access by signing notifications to remove nodes from the mesh, immediately blocking further communication.                      |
|  17 | Current integrations include Android and various cloud providers, with future plans to connect HPC and cloud workflows with Lawrence Livermore National Lab. |
|  18 | The project collaborates with the A2A protocol and supports agents built on frameworks like Codex and OpenCode.                                              |

# Video

[![Video thumbnail](https://img.youtube.com/vi/wB5-lqrDCbw/hqdefault.jpg)](https://www.youtube.com/watch?v=wB5-lqrDCbw)

[Watch on YouTube](https://www.youtube.com/watch?v=wB5-lqrDCbw)
