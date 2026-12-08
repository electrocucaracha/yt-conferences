---
layout: default
title: "Agentic AI: Let’s Build a Reference Architecture, Live? or at Least Try! - Ricardo Rocha, CERN"
nav_order: 385
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Ricardo, chairing the CNCF End User Technical Advisory Board, led an interactive session at KubeCon to collaboratively define a reference architecture for agentic AI workloads."
resource: "https://www.youtube.com/watch?v=Gm0Hs5quNTE"
youtube_stats:
  view_count: 2173
  like_count: 17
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

Ricardo, chairing the CNCF End User Technical Advisory Board, led an interactive session at KubeCon to collaboratively define a reference architecture for agentic AI workloads.
The discussion aimed to capture real-world end user experiences, focusing on critical layers such as the gateway, orchestration, inference, and infrastructure.
Participants identified key components including Envoy, LiteLLM, and Agent Gateway for ingress and routing, while emphasizing the importance of preserving caller identity, implementing strict egress controls, and handling privacy through data tokenization.
The group also explored sandboxing technologies like Kata, GVisor, and Firecracker, as well as inference engines such as vLLM, Triton, and Dynamo, noting the distinct challenges of long-lived versus one-shot agents.
Ricardo encouraged attendees to submit their own reference architectures to the CNCF end user portal to help identify community gaps and potentially earn KubeCon speaking opportunities.

# Main Points

|   # | Main point                                                                                                                                      |
| --: | ----------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | The CNCF End User Technical Advisory Board aims to be the voice of the end user community by organizing groups and driving content.             |
|   2 | Reference architectures are created to document how end users build with CNCF projects, including problems, successes, and necessary glue code. |
|   3 | The goal of the session was to collaboratively design a reference architecture for running agentic AI workloads.                                |
|   4 | The architecture includes a gateway layer for entry points, handling rate limiting, token limits, authorization, and identity.                  |
|   5 | Preserving caller identity through the chain to the model is critical for traceability and accountability.                                      |
|   6 | Privacy concerns require tokenizing and anonymizing sensitive data before sending it to inference engines.                                      |
|   7 | Tools mentioned for the gateway layer include Envoy, Agent Gateway, and LiteLLM for routing and access control.                                 |
|   8 | Egress control is essential for restricting agent access to specific domains or URLs based on least privilege.                                  |
|   9 | The orchestration layer involves frameworks like LangChain and N8N, with debates on where to place software layers and state management.        |
|  10 | Some users implement custom harnesses within applications to reuse user sessions for identity and permissions.                                  |
|  11 | Sandboxing and checkpointing are key topics, with use cases ranging from long-lived agents to one-shot queries.                                 |
|  12 | Isolation technologies discussed include Kata containers, GVisor, Bubblewrap, and Firecracker.                                                  |
|  13 | Inference runtimes mentioned include Dynamo, Triton, vLLM, Ollama, SGLang, and Llama.cpp.                                                       |
|  14 | Distributed inference and routing between multiple endpoints for cost and load optimization are common practices.                               |
|  15 | Deployment environments vary, with a mix of public cloud, on-premises, and hybrid setups.                                                       |
|  16 | Observability for agentic AI includes specific tools like Jawsor and LangFuse beyond traditional cloud-native stacks.                           |
|  17 | End users are encouraged to submit their reference architectures to endusers.cncf.io to contribute to the community.                            |
|  18 | Submissions may qualify for keynote time at KubeCon and points in the end user contributor program.                                             |
|  19 | The CNCF plans to create domain-based reference architectures by aggregating common patterns from multiple submissions.                         |
|  20 | User groups exist for specific domains like platform engineering, public sector, research, and telecom.                                         |
|  21 | There is no dedicated Agentic AI user group, as the topic is discussed within existing domain-specific groups.                                  |
|  22 | Participation in the community is open via mailing lists, Slack channels, and public meetings held every third Monday.                          |

# Video

[![Video thumbnail](https://img.youtube.com/vi/Gm0Hs5quNTE/hqdefault.jpg)](https://www.youtube.com/watch?v=Gm0Hs5quNTE)

[Watch on YouTube](https://www.youtube.com/watch?v=Gm0Hs5quNTE)
