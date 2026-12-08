---
layout: default
title: "Kubernetes Solutions for Agent-Shaped Problems - Tim Hockin & Dmitry Berkovich, Google"
nav_order: 176
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "At KubeCon, presenters introduced Agent Substrate, an open-source system designed to address the inefficiencies of running agentic workloads on Kubernetes, specifically targeting issues like bursty..."
resource: "https://www.youtube.com/watch?v=G-8hPDtRVB8"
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

At KubeCon, presenters introduced Agent Substrate, an open-source system designed to address the inefficiencies of running agentic workloads on Kubernetes, specifically targeting issues like bursty traffic, untrusted code execution, and the need for immediate human-in-the-loop responses.
The solution is built on three core principles: security through default isolation and sandboxing, density by ensuring idle agents consume near-zero resources, and speed by enabling agent wake-up times of approximately 100 milliseconds.
The architecture utilizes a two-layer system where Kubernetes pods act as workers managed by a node-level outlet, allowing multiple actors to run within a single worker while maintaining strict isolation via a custom network layer called 8net.
This design supports a "brains and hands" model, enabling managed AI services to handle the agentic loop externally while executing sensitive tasks within the user’s secure, auditable infrastructure.
By leveraging snapshotting and durable storage, Agent Substrate allows for rapid resumption of state, aiming to support billions of agents per cluster with high activation rates, thereby offering a scalable alternative to traditional pod-per-agent patterns that suffer from poor resource utilization and high latency.

# Main Points

|   # | Main point                                                                                                                                                                                                                                    |
| --: | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | Agent Substrate is an open-source system designed to run agentic workloads efficiently on Kubernetes by addressing issues with bursty traffic, untrusted code isolation, and human-in-the-loop latency.                                       |
|   2 | Traditional Kubernetes pod-based agent execution suffers from slow startup times, wasted resources during idle periods, and high latency due to the need to recreate sandboxes for each session.                                              |
|   3 | The system is built on three core principles: security (secure by default with blocked networking and sandboxing), density (idle agents consume near-zero resources), and speed (agents wake up in approximately 100 milliseconds).           |
|   4 | Aspirational goals include supporting billions of agents in a single cluster with over 10,000 activations per second.                                                                                                                         |
|   5 | The architecture consists of two layers: a Kubernetes-level platform admin layer for resource configuration and an Agent Substrate control plane for managing actors and policies.                                                            |
|   6 | Key terminology includes Actor (the running unit), Actor Template (configuration definition), Worker (Kubernetes pod running multiple actors), Outlet (node-level manager), and 8net (networking layer with router and egress).               |
|   7 | Security is enforced through 8net, where actors lack direct IP addresses; all ingress is routed via a smart router, and all egress is filtered by a policy enforcement point that injects credentials or rejects requests.                    |
|   8 | Density is achieved by suspending idle actors, taking snapshots of memory, root filesystem, and volumes, and uploading them to durable storage to free up resources.                                                                          |
|   9 | Speed is optimized by resuming actors from snapshots; if the OCI image changes, memory and root filesystem layers are discarded, forcing a cold start from the persistent volume layer.                                                       |
|  10 | A common use case involves splitting the agentic loop (brains) from the execution environment (hands), allowing managed agents like Gemini to run logic externally while executing code in a secure, auditable on-premise Kubernetes cluster. |
|  11 | The policy enforcement point is a pluggable component that captures outbound traffic into HTTP CONNECT requests, allowing for third-party integration and strict network control.                                                             |
|  12 | Auto-scaling is currently manual or basic HPA-based, as standard metrics are insufficient for the rapid wake-sleep cycles of agents; advanced signaling is a future goal.                                                                     |
|  13 | Production deployments have been active since version 0.2, with version 1.0 recently released, supporting various sandboxing technologies like gVisor and Cloud Hypervisor.                                                                   |
|  14 | Suspended actors are initially snapshotted to local disk and asynchronously uploaded to cloud storage after five minutes to maximize I/O utilization and enable resumption on the same node.                                                  |
|  15 | The system is not limited to agents and can run arbitrary workloads, though it is optimized for agent-like patterns with high idle-to-active ratios.                                                                                          |
|  16 | Wake-up triggers are currently HTTP-driven, with TCP support planned for the future, while UDP is not yet supported.                                                                                                                          |
|  17 | Changing the OCI image invalidates memory and root filesystem snapshots, requiring a cold start from the volume layer, which is why durable directories are critical for data persistence.                                                    |
|  18 | The project aims to provide a self-hosted alternative to managed services like Vercel or Cloudflare, catering to enterprises with strict data privacy and audit requirements.                                                                 |
|  19 | Future developments include integrating queuing mechanisms for high-throughput ingress and exploring deeper integration of agent harnesses within the substrate for automatic suspension during network waits.                                |

# Video

[![Video thumbnail](https://img.youtube.com/vi/G-8hPDtRVB8/hqdefault.jpg)](https://www.youtube.com/watch?v=G-8hPDtRVB8)

[Watch on YouTube](https://www.youtube.com/watch?v=G-8hPDtRVB8)
