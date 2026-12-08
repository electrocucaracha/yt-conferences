---
layout: default
title: "Pods Are Not Enough for AI Agents, Meet Agent-substrate - Christian Posta, Solo.io"
nav_order: 53
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Christian Posta, Global Field CTO at solo.io, presents Agent Substrate, a 1.0 release infrastructure layer designed to overcome the friction of running stateful, long-running AI agents on Kubernetes."
resource: "https://www.youtube.com/watch?v=gzga1kARmxI"
youtube_stats:
  view_count: 0
  like_count: 42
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

Christian Posta, Global Field CTO at solo.io, presents Agent Substrate, a 1.0 release infrastructure layer designed to overcome the friction of running stateful, long-running AI agents on Kubernetes.
He explains that traditional Kubernetes assumptions—such as stateless, horizontally scalable microservices—break down when agents require persistent state, dynamic code execution, and extended idle periods, leading to excessive stress on the Kubernetes API server.
Agent Substrate solves this by decoupling "actors" (agent sessions) from underlying compute resources, allowing for the snapshotting and resumption of agent states in pluggable storage while maintaining durable identity and strict security policies.
Through a live demo, Posta illustrates how multiple actors can run in isolated sandboxes within a single worker pod, with the system automatically suspending idle actors to free up capacity and rehydrating them upon request.
Furthermore, the system enforces secure egress traffic via Agent Gateway, which injects credentials and actor identities into outbound calls to prevent credential leakage and ensure auditability, while the complementary K Agent project provides higher-level management for agent lifecycles and user conversations.

# Main Points

|   # | Main point                                                                                                                                                                                                                                  |
| --: | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | Christian Posta, Global Field CTO at solo.io, presented Agent Substrate, a project he co-developed with Google after realizing both organizations were building similar agentic infrastructure solutions.                                   |
|   2 | The 1.0 release of Agent Substrate is production-ready and currently used by customers in regulated environments, supported by a newly released book detailing the technology.                                                              |
|   3 | Kubernetes faces friction when running AI agents because standard microservice assumptions, such as statelessness, known code behavior, and constant activity, do not apply to agent workloads.                                             |
|   4 | AI agents often generate untested code, accumulate specific state for tasks, and spend significant time waiting for human input or external events, which conflicts with Kubernetes' design for hot, stateless pods.                        |
|   5 | Running one pod per agent session creates immense stress on the Kubernetes API server due to high object cardinality, necessitating a decoupling of sessions from underlying compute resources.                                             |
|   6 | Agent Substrate acts as a control plane layer above Kubernetes that manages actors, decoupling their state, identity, and policy from specific pods or virtual machines.                                                                    |
|   7 | The system uses a custom Kubernetes resource called Worker Pool to define compute capacity, while Actor Templates and Actor instances are managed as objects within the Substrate control plane rather than as Kubernetes custom resources. |
|   8 | Substrate supports snapshotting idle actors to storage, allowing them to be suspended to free up compute and later rehydrated on any available worker when new requests arrive.                                                             |
|   9 | The architecture targets handling up to a billion object changes per cluster, with a North Star goal of supporting one billion actors per cluster with activation times under 100 milliseconds.                                             |
|  10 | Security is enforced by treating actors as potentially hostile, locking down sandboxes (such as gVisor or microVMs) and blocking all network egress unless explicitly allowed by policy.                                                    |
|  11 | An egress gateway, demonstrated using Agent Gateway, intercepts outbound traffic to inject credentials from a vault and enforce policies, preventing the leakage of API keys or tokens stored within the agent environment.                 |
|  12 | Substrate assigns durable identities to actors, enabling the injection of JWTs or other identity tokens into outbound requests so that external services can attribute actions to specific agent instances.                                 |
|  13 | The K Agent project, which reached 1.0 release, sits on top of Substrate to provide higher-level abstractions, including user conversation management, safe rollouts, and versioning of agents.                                             |
|  14 | A calculator tool is available on kagent.dev to help users estimate infrastructure requirements, cost savings from avoiding idle pods, and potential activation times for their specific workloads.                                         |

# Video

[![Video thumbnail](https://img.youtube.com/vi/gzga1kARmxI/hqdefault.jpg)](https://www.youtube.com/watch?v=gzga1kARmxI)

[Watch on YouTube](https://www.youtube.com/watch?v=gzga1kARmxI)
