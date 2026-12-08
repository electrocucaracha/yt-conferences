---
layout: default
title: "Agents Fail. Workflows Recover. Durable Agent Orchestration... Diana Zawadzki & Shijie Sheng, Uber"
nav_order: 321
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Diana and Sijia from Uber’s open-source Cadence team present a solution for durable agent orchestration, addressing the critical issue of agents failing during long-running tasks due to crashes, AP..."
resource: "https://www.youtube.com/watch?v=n8t6AblQUMY"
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

Diana and Sijia from Uber’s open-source Cadence team present a solution for durable agent orchestration, addressing the critical issue of agents failing during long-running tasks due to crashes, API limits, or logical errors.
By treating individual model and tool calls as discrete "activities" coordinated within a "workflow," Cadence records progress in a separate service, allowing replacement workers to resume execution from the exact point of failure without repeating completed work or incurring redundant token costs.
The speakers demonstrate this durability through a live production example of a service error analyzer, showing how Cadence automatically retries failed API calls, incorporates human-in-the-loop signals for decision-making, and recovers from worker crashes by replaying stored history.
They highlight significant efficiency gains, noting that in their demo, recovery required zero new model calls and halved token usage compared to raw execution, while also introducing a "workflow reset" feature that acts as a control-Z for reverting agent actions.
Finally, they explain that Cadence serves as a reliable infrastructure layer for agents, distinct from deployment tools, and is already powering hundreds of thousands of agentic workflows at Uber and other companies like NetApp and DoorDash.

# Main Points

|   # | Main point                                                                                                                                                                                                   |
| --: | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
|   1 | Cadence provides durable agent orchestration by recording workflow progress in a separate service, allowing replacement workers to resume tasks without repeating completed work.                            |
|   2 | Agents commonly fail due to external issues like API rate limits, internal loops, unsupported conclusions, waiting on human review, or worker crashes.                                                       |
|   3 | Production-grade systems must assume that every component, including agents, can and will fail, requiring external durability mechanisms rather than relying solely on model intelligence.                   |
|   4 | At Uber, Cadence supports over 4,000 use cases including infrastructure, payments, and product workflows, with the Agent Executor service hosting 830,000 agentic workflows in September.                    |
|   5 | Agent workflows are structurally similar to traditional workflows because both call unreliable APIs and wait for human input, making progress recording equally beneficial for both.                         |
|   6 | A production service error analyzer at Uber recorded 36,000 runs in 30 days, with approximately 6,000 timeouts initially, but recent measurements show zero failures after investigating worker pool issues. |
|   7 | The demo showcased a checkout service error analysis where Cadence automatically retried a rate-limited API call without code changes and allowed human intervention via signals to refine the agent's plan. |
|   8 | When a worker crashed during the demo, a new worker picked up the task by replaying stored history, reconstructing state without incurring extra token costs for completed steps.                            |
|   9 | Measured token savings from Cadence recovery included half the model responses, input tokens, output tokens, and logical tokens, with zero new calls made during recovery.                                   |
|  10 | Cadence offers a "Control Z" feature for agents, allowing users to revert workflows to a previous step to undo hallucinations or errors without relying on the agent to self-correct.                        |
|  11 | Analysis of 32,000 runs showed that Cadence recovered from at least one failure in each case, with timeouts often linked to worker response issues or activity pickup problems.                              |
|  12 | To make agents durable, developers should wrap model and tool calls as activities, define workflow order, set retry policies, include human-in-the-loop steps, and inspect workflow history for failures.    |
|  13 | Cadence is a CNCF project with an open-source community-driven approach, distinct from Temporal, which is a 2019 fork that has since diverged in features and vendor lock-in concerns.                       |
|  14 | Guardrails for agent behavior can be implemented using KVM-based sandboxes for isolation on activities or by adding guardrail functions as additional tooling calls in the SDK.                              |
|  15 | Cadence operates at the application layer to ensure durability, complementing deployment layers like agent substrates by saving state externally to enable recovery and history rewinding.                   |
|  16 | Best practices for keeping Cadence running include balancing host scheduling, avoiding workflow ID collisions that cause shard overload, and using "continue as new" to manage history size limits.          |
|  17 | Human intervention is necessary not because agents are insufficiently smart, but to provide observability and safety boundaries, ensuring agents operate reliably within complex distributed systems.        |

# Video

[![Video thumbnail](https://img.youtube.com/vi/n8t6AblQUMY/hqdefault.jpg)](https://www.youtube.com/watch?v=n8t6AblQUMY)

[Watch on YouTube](https://www.youtube.com/watch?v=n8t6AblQUMY)
