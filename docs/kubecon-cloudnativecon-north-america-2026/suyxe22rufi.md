---
layout: default
title: "From Black-Box to Auditable AI-Grid: A... Fatih E. Nar, Red Hat & Andrew Hendrickson, FCC"
nav_order: 90
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: Andy Hendrickson and Fati No present a framework for integrating AI into critical telecommunications networks while maintaining strict accountability and auditability.
resource: "https://www.youtube.com/watch?v=suYxe22rUFI"
youtube_stats:
  view_count: 0
  like_count: 1021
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

Andy Hendrickson and Fati No present a framework for integrating AI into critical telecommunications networks while maintaining strict accountability and auditability.
As AI shifts from recommending actions to participating in operational control loops for mission-critical services like 911, traditional logs are insufficient to explain the "why" behind automated decisions.
To address this, the speakers propose "bounded reproducibility," a governance model that ensures the rules, evidence, and decision processes surrounding probabilistic AI outputs are deterministic and verifiable, even if the model’s specific wording varies.
This approach involves a multi-layered architecture that validates AI recommendations against regulatory standards, such as FCC and 3GPP rules, and requires that every action be backed by citable evidence before execution.
The presentation highlights practical challenges, including the power consumption of AI accelerators, the need for continuous model retraining due to data drift, and the importance of human oversight for high-risk actions.
By leveraging cloud-native tools like Open Policy Agent and Model Context Protocol, operators can create a transparent audit trail that satisfies existing regulatory obligations without waiting for new AI-specific telecommunications laws.

# Main Points

|   # | Main point                                                                                                                                                                                           |
| --: | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | AI is shifting from recommending actions to participating in operational network decisions, creating a need for reconstructable audit trails.                                                        |
|   2 | Traditional records like logs and change histories often fail to explain why an AI model made a specific decision, creating an accountability gap.                                                   |
|   3 | Investigators and regulators ask four key questions: which model version was used, what evidence informed the decision, if the model stayed within validated bounds, and if a human could intervene. |
|   4 | The concept of "bounded reproducibility" ensures that while AI outputs may vary, the governance rules and evidence supporting the decision remain auditable and consistent.                          |
|   5 | Deterministic governance focuses on making the decision-making process verifiable rather than forcing the probabilistic AI model itself to be deterministic.                                         |
|   6 | Existing regulatory obligations for network reliability and emergency service continuity remain unchanged even when AI is integrated into operations.                                                |
|   7 | The proposed architecture includes layers for observability data, context building, inference, a three-step governance layer, and actuation.                                                         |
|   8 | The governance layer applies rule-based checks from standards, retrieves evidence from curated knowledge bases, and validates AI claims before action.                                               |
|   9 | Actions must be backed by citations from the evidence base; if a decision cannot be mapped to valid rules and evidence, it should not proceed.                                                       |
|  10 | Human oversight is mandatory for mission-critical actions, such as taking down a cell sector during an active 911 call or when neighbor cells lack capacity.                                         |
|  11 | AI deployment in telecom falls into two categories: improving network performance (AI for networks) and leveraging infrastructure for new services.                                                  |
|  12 | Resource constraints vary by network tier, with edge devices having limited VRAM and power budgets compared to core data centers.                                                                    |
|  13 | Cloud-native approaches use tools like OPA and Kyverno to define policies, with Git serving as the single source of truth for model and rule versioning.                                             |
|  14 | Agentic AI systems require strict controls on tool usage and model access to prevent unauthorized actions, enforced through MCP gateways and policy engines.                                         |
|  15 | Adding AI to workflows increases power consumption and heat, requiring careful balance between performance gains and sustainability.                                                                 |
|  16 | Key barriers to adoption include economic costs, organizational talent gaps, continuous governance needs, and tooling complexity.                                                                    |
|  17 | Data drift requires continuous model retraining and MLOps practices to maintain accuracy as real-world conditions change.                                                                            |
|  18 | Agent implementations must include termination gates to prevent infinite loops that waste computational resources and tokens.                                                                        |
|  19 | RAG implementations require deep understanding of vector databases and chunking strategies to be effective; naive use often leads to poor results.                                                   |
|  20 | LLMs may misinterpret regulatory documents or hallucinate citations, necessitating human review for high-stakes decisions.                                                                           |
|  21 | A hybrid approach combining regulatory rules, operational best practices, and operator expertise is recommended for robust AI governance.                                                            |

# Video

[![Video thumbnail](https://img.youtube.com/vi/suYxe22rUFI/hqdefault.jpg)](https://www.youtube.com/watch?v=suYxe22rUFI)

[Watch on YouTube](https://www.youtube.com/watch?v=suYxe22rUFI)
