---
layout: default
title: "Untrusted Code on Secure... Mofi Rahman, Drew Brown, Kaslin Fields, Olivier Bourgeois & Casey West"
nav_order: 339
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: 'This workshop transcript details a hands-on session on Agent Substrate, a new open-source project that introduces "actors" to Kubernetes to enable secure, stateful sandboxes for AI agents.'
resource: "https://www.youtube.com/watch?v=k_846mYXpys"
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

This workshop transcript details a hands-on session on Agent Substrate, a new open-source project that introduces "actors" to Kubernetes to enable secure, stateful sandboxes for AI agents.
The presenter explains that unlike traditional pods, which are often idle while waiting for user input or tool calls, actors can be suspended and resumed from a specific state, allowing for massive compute over-subscription and scaling up to 100 million actors on a single cluster.
Participants set up a Google Cloud environment to build a simple Go application, creating worker pools, actor templates, and individual actors to demonstrate how state is preserved across suspend and resume cycles.
The session further covers implementing egress policies to control network access, defining custom idle logic to automatically suspend inactive actors, and utilizing Prometheus metrics for observability.
By the end, the workshop illustrates how Agent Substrate optimizes resource usage for agentic workloads by treating them as lightweight, stateful processes rather than persistent containers.

# Main Points

|   # | Main point                                                                                                                                 |
| --: | ------------------------------------------------------------------------------------------------------------------------------------------ |
|   1 | The workshop focuses on Agent Substrate, a new open-source project for running secure sandboxes on Kubernetes.                             |
|   2 | Participants must create a free account at skills.google and join the classroom via a provided form to access the lab environment.         |
|   3 | The lab requires a laptop and uses Google Cloud Shell to provision a pre-configured GKE cluster without needing a personal cloud account.  |
|   4 | Agent Substrate introduces a new primitive called "actors" that run on top of Kubernetes pods, adding a new magnitude of scaling.          |
|   5 | Unlike traditional pods, actors can be suspended and resumed from their exact state, enabling high over-subscription of compute resources. |
|   6 | The system uses PostgreSQL for storage to support batching and commits, which etcd was not designed to handle at this scale.               |
|   7 | A router multiplexes network traffic to actors, allowing a single router to proxy millions of actors without assigning unique IPs to each. |
|   8 | Three new Custom Resource Definitions (CRDs) are introduced: Actor, ActorTemplate, and Worker.                                             |
|   9 | ActorTemplates are immutable blueprints; creating a new version is required to change the actor's base image or configuration.             |
|  10 | A "golden snapshot" is created when an actor template is defined, allowing new actors to start in a ready state without re-initialization. |
|  11 | Actors are suspended by default to save compute, and requests are held by the router until an actor is resumed.                            |
|  12 | Egress policies are deny-by-default, requiring explicit gateway policies to allow actors to communicate with external services like LLMs.  |
|  13 | The workshop demonstrates connecting an actor to a Gemini model by configuring an egress gateway and policy.                               |
|  14 | State persistence is achieved by storing CPU, memory, and specific file system paths (e.g., /data) during suspension.                      |
|  15 | Idle detection is defined by the application developer; the lab uses a 3-second timeout to suspend actors after inactivity.                |
|  16 | Over-subscription allows running more actors than available workers by rapidly suspending and resuming them as requests arrive.            |
|  17 | Observability is provided through Prometheus metrics and Google Cloud Monitoring dashboards for tracking actor states and latency.         |
|  18 | Actors can be migrated between workers by deleting the underlying pod and resuming the actor on a different worker.                        |
|  19 | The project aims to support up to 100 million actors on a single Kubernetes cluster, with a goal of one billion by year-end.               |
|  20 | Agent Substrate differs from Agent Sandbox by using actors for short-lived, stateful workloads rather than long-running pods.              |
|  21 | Each actor has a unique identity with mTLS certificates, and permissions can be managed via OpenFGA policies.                              |
|  22 | The community meets every Thursday at 10:00 AM EST to discuss development and use cases for the open-source project.                       |

# Video

[![Video thumbnail](https://img.youtube.com/vi/k_846mYXpys/hqdefault.jpg)](https://www.youtube.com/watch?v=k_846mYXpys)

[Watch on YouTube](https://www.youtube.com/watch?v=k_846mYXpys)
