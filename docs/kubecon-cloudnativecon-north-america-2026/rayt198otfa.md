---
layout: default
title: "Lessons Learned Sandboxing Agents with... Peter Jausovec, Nina Polshakova & Eitan Yarmush, Solo.io"
nav_order: 177
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Engineers from Solo.io presented lessons learned on sandboxing AI agents using the Agent Substrate framework, explaining that traditional Kubernetes workloads are ill-suited for agents due to their..."
resource: "https://www.youtube.com/watch?v=rAyt198OTFA"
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

Engineers from Solo.io presented lessons learned on sandboxing AI agents using the Agent Substrate framework, explaining that traditional Kubernetes workloads are ill-suited for agents due to their long-lived, stateful, and mostly idle nature.
The team evaluated existing solutions like SRT, Agent Sandbox, and Open Shell, finding that while these tools offered partial isolation, they failed to decouple identity from the pod or efficiently manage idle resources.
Consequently, they contributed to Agent Substrate, which introduces the "actor" as a new compute primitive that holds no compute while suspended, restores in milliseconds, and maintains stable identity independent of the underlying infrastructure.
The presentation highlighted that KAgent 1.0 has been rebased on this substrate, enabling secure execution where egress is denied by default, credentials are injected externally, and session state is stored as encrypted data.
A live demo demonstrated how cloud-managed agents can run on local Kubernetes clusters with strict data isolation between sessions and dynamic egress policy enforcement, ensuring that sensitive data remains siloed within the user’s environment.

# Main Points

|   # | Main point                                                                                                                                                         |
| --: | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
|   1 | Agents are long-lived, stateful, and mostly idle workloads that require isolation for security.                                                                    |
|   2 | A sandbox defines what an agent can see, touch, call, and persist, including file system, network, tools, credentials, identity, and cleanup.                      |
|   3 | Previous solutions like SRT, Agent Sandbox, and Open Shell had limitations such as shared host kernels, idle resource consumption, or internal egress enforcement. |
|   4 | Agent Substrate was built to decouple compute from the agent, allowing idle agents to hold no compute and restore in milliseconds.                                 |
|   5 | The actor is the new compute primitive for the AI era, possessing its own identity independent of the hosting pod.                                                 |
|   6 | KAgent 1.0 is completely rebased on Agent Substrate, breaking the API into harness, agent template, and actor template components.                                 |
|   7 | KAgent v1 introduces sandbox templates that define OCI images, preloaded directories, and skills for secure execution.                                             |
|   8 | Isolation is table stakes, but the hard part is implementing pause and resume capabilities for agents.                                                             |
|   9 | All security controls, including egress and credentials, must reside outside the agent to assume the agent is compromised.                                         |
|  10 | Identity must follow the actor across different compute resources to maintain stable authentication and authorization.                                             |
|  11 | A suspended agent is stored as encrypted data in object storage, requiring careful management of retention and access.                                             |
|  12 | The sandbox runtime is now part of the data format, meaning snapshots may only restore with specific runtime configurations.                                       |
|  13 | Cloud-managed agents from providers like Anthropic can run on local Kubernetes clusters using KAgent's sandbox template API.                                       |
|  14 | A demo showed that sessions of the same agent maintain data isolation between them.                                                                                |
|  15 | Egress policies are dynamic and can be updated at runtime to allow or deny specific network requests.                                                              |
|  16 | Running LLMs and agents in the same cluster is possible, with ongoing work to snapshot GPU state for integrated inference.                                         |

# Video

[![Video thumbnail](https://img.youtube.com/vi/rAyt198OTFA/hqdefault.jpg)](https://www.youtube.com/watch?v=rAyt198OTFA)

[Watch on YouTube](https://www.youtube.com/watch?v=rAyt198OTFA)
