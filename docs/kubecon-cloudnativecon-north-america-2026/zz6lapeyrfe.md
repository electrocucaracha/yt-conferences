---
layout: default
title: "Your Agent Needs a Platform: Cloud Native Infrastructure for Multi-Agent... Soham Ghadge, GenbaNEXT"
nav_order: 233
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Soham Khadge, a founding AI engineer at Genba Next, presents a strategy for building robust agentic AI systems by leveraging existing cloud-native infrastructure to solve common production challeng..."
resource: "https://www.youtube.com/watch?v=Zz6LaPEYRFE"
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

Soham Khadge, a founding AI engineer at Genba Next, presents a strategy for building robust agentic AI systems by leveraging existing cloud-native infrastructure to solve common production challenges such as agent crashes, rate limits, and lack of observability.
He argues that agentic systems should be treated like distributed microservices, utilizing Kubernetes Custom Resource Definitions (CRDs) to define agents as standardized objects with specific permissions and scaling parameters, which ensures consistent configuration and automatic recovery from failures.
To address the high cost of redundant LLM calls when agents crash mid-task, the talk highlights using Dapr workflows to save execution state and model responses outside the pod, allowing the system to resume from the last successful step rather than restarting the entire process.
Additionally, the solution employs NATS JetStream for message queuing and concurrency control to prevent model overload, while OpenTelemetry provides the necessary observability to track non-deterministic agent behaviors.
The core conclusion is that by reusing established cloud-native tools for scheduling, state management, and monitoring, developers can mitigate the unique instability of LLM-driven agents without reinventing the wheel.

# Main Points

|   # | Main point                                                                                                                                                                                       |
| --: | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
|   1 | The talk presents how to use cloud-native infrastructure to build robust agentic AI systems, addressing production issues like crashes, rate limits, and observability gaps.                     |
|   2 | Demo environments often fail in production due to agent crashes, slow model responses, rate limit errors, and repeated work that incurs additional LLM costs.                                    |
|   3 | High task concurrency overloads models, triggering rate limit errors, while agent observability is harder than microservices because execution order and causes of failure are opaque.           |
|   4 | Existing cloud-native solutions developed for microservices can be reused for agentic systems to mitigate these problems without reinventing the wheel.                                          |
|   5 | Agents should be defined as Kubernetes Custom Resource Definitions (CRDs) in YAML files to specify replicas, permissions, and scope, ensuring consistent configuration and automatic restarts.   |
|   6 | Kubernetes operators read these definitions to start agents, allowing the system to automatically replace crashed agents with identical copies based on the stored configuration.                |
|   7 | Kubernetes handles agent scheduling and resource allocation, automatically provisioning additional memory or scaling agent copies to prevent crashes from memory errors or high task volumes.    |
|   8 | Dapr workflows save the state of AI model calls outside the pod, allowing the system to resume from the last successful step after a crash rather than restarting the entire task.               |
|   9 | Storing responses externally prevents redundant LLM calls and costs when an agent restarts, as Dapr can reuse saved answers for completed steps.                                                 |
|  10 | Retry rules defined in Dapr allow the system to check previous failure states and manage retries effectively, avoiding duplicate execution of the same actions.                                  |
|  11 | Agent queues function like Redis queues to manage task scheduling, ensuring that if one agent crashes, the task can be resumed by another copy without failing subsequent agents.                |
|  12 | Concurrency limits are managed by holding tasks in a queue and dynamically assigning them to available agent copies, preventing system overload during peak demand.                              |
|  13 | OpenTelemetry is used for observability, maintaining state and logs outside the pod to provide complete visibility into agent actions and facilitate debugging during retries.                   |
|  14 | The core principle is to treat agentic systems as distributed systems, identifying failure points and applying standard microservice infrastructure patterns to ensure reliability.              |
|  15 | In the speaker's implementation, agents are triggered by a backend service rather than directly by users, reducing prompt injection risks, while guardrails are applied to user-facing chatbots. |

# Video

[![Video thumbnail](https://img.youtube.com/vi/Zz6LaPEYRFE/hqdefault.jpg)](https://www.youtube.com/watch?v=Zz6LaPEYRFE)

[Watch on YouTube](https://www.youtube.com/watch?v=Zz6LaPEYRFE)
