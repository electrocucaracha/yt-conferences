---
layout: default
title: "What monday.com's 500+ Engineers and AI Agents Have in... David Gohberg & Marek Pelka, monday.com"
nav_order: 83
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Monday.com engineers presented a solution to the trust gap in AI agent-generated code by leveraging their shared staging environment for isolated, high-fidelity testing."
resource: "https://www.youtube.com/watch?v=qs2NWQdRxOE"
youtube_stats:
  view_count: 0
  like_count: 2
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

Monday.com engineers presented a solution to the trust gap in AI agent-generated code by leveraging their shared staging environment for isolated, high-fidelity testing.
Instead of relying on slow, expensive full environment copies or inaccurate mocks, they developed an abstraction layer that allows agents to run services locally while exposing them to the cluster via the open-source project Miro.
This approach solves isolation challenges at multiple levels, including request routing, database branching, and message queue splitting, ensuring that agent changes do not interfere with other traffic or shared state.
The system enables agents to provision environments in approximately 10 seconds, providing a fast, affordable, and realistic feedback loop that closely mirrors production behavior.
As a result, Monday.com has successfully merged 22,000 agent-created pull requests with only 1% requiring rework, and the tooling has also been adopted by human developers and non-technical stakeholders for collaborative validation.

# Main Points

|   # | Main point                                                                                                                                                               |
| --: | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
|   1 | Monday.com engineers and AI agents share a common approach to validating agent-built code before merging.                                                                |
|   2 | The organization merged 22,000 pull requests by agents in three months, with 80% requiring zero human touch and only 1% needing reversion or rework.                     |
|   3 | The system integrates multiple triggers, including Monday tasks, GitHub events, Slack messages, and APIs, connecting them to various runtimes.                           |
|   4 | Initial reliance on basic feedback like unit tests and linters proved insufficient for complex multi-agent systems requiring higher confidence.                          |
|   5 | Lightweight isolated environments offer speed and affordability but require extensive mocking, which does not scale well for complex integrations.                       |
|   6 | Full production copies provide realistic testing but are slow to provision, taking approximately 30 minutes, and are expensive to maintain.                              |
|   7 | Configuration drift between development and production environments can cause issues that work in development but fail in production.                                    |
|   8 | The team adopted a shared staging environment as the base for agent validation due to its speed, availability, and similarity to production.                             |
|   9 | An abstraction layer was built to allow multiple agents to work on the shared environment without interfering with each other.                                           |
|  10 | Request-level isolation is achieved by labeling agent requests with metadata, such as OpenTelemetry headers, to route them appropriately.                                |
|  11 | Shared resources like databases, message queues, and external APIs require specific isolation strategies to prevent cross-agent interference.                            |
|  12 | Traditional request isolation via deploying new service instances creates significant management overhead and is too slow for fast agent feedback loops.                 |
|  13 | The solution uses an open-source project called Miro to run services locally within the agent runtime while exposing them to the cluster.                                |
|  14 | Miro allows local services to access cluster resources like file systems and networks without requiring deployments inside the cluster.                                  |
|  15 | Database isolation is handled by Miro automatically creating database branches for each agent session, with options for empty, subset, or full data copies.              |
|  16 | Message queue isolation is achieved by Miro consuming the original queue and forwarding messages to per-agent queues based on metadata matching.                         |
|  17 | External API side effects are managed on a case-by-case basis, often by disabling side effects at the application layer when requests are identified as agent-generated. |
|  18 | A single configuration file next to the service defines how it should be mirrored, including dependencies and side effects, for agent sessions.                          |
|  19 | The approach reduces environment provisioning time to an average of 10 seconds, primarily reflecting service startup time rather than infrastructure overhead.           |
|  20 | The solution is affordable for agents as it reuses existing runtime resources, and developers can run services locally on their machines.                                |
|  21 | The system maintains high realism, with no reported cases of agent-validated changes breaking in production.                                                             |
|  22 | Developers have adopted the same tools, with internal surveys showing high satisfaction and recommendation rates for the shared environment approach.                    |
|  23 | The infrastructure enables agent-to-agent and agent-to-human collaboration, allowing non-technical users like designers to validate changes via routing keys.            |
|  24 | This collaboration model allows users to interact with remote agents on live changes without needing to set up local development environments.                           |

# Video

[![Video thumbnail](https://img.youtube.com/vi/qs2NWQdRxOE/hqdefault.jpg)](https://www.youtube.com/watch?v=qs2NWQdRxOE)

[Watch on YouTube](https://www.youtube.com/watch?v=qs2NWQdRxOE)
