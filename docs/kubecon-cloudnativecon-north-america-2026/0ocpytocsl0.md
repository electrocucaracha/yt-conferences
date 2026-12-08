---
layout: default
title: "How Far Are Open-Source LLMs from Running Real Kubernetes Operations? A... Hoon Jo, KubernetesLab"
nav_order: 169
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "At KubeCon, a CNCF ambassador presented a comprehensive evaluation of AI agents managing Kubernetes clusters, comparing commercial models against open-weight models under 100 billion parameters."
resource: "https://www.youtube.com/watch?v=0OCPyTOcsl0"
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

At KubeCon, a CNCF ambassador presented a comprehensive evaluation of AI agents managing Kubernetes clusters, comparing commercial models against open-weight models under 100 billion parameters.
The speaker detailed a rigorous testing methodology involving 14 models, three different harnesses, and 10 distinct scenarios, including routine tasks and complex troubleshooting, to assess both accuracy and safety.
The results indicated that while mid-sized open-weight models like Qwen and Gemma perform well on routine tasks, they often exhibit unsafe behaviors or incorrect actions in complex scenarios, such as attempting to fix issues outside their scope or creating fake resources.
In contrast, commercial models consistently demonstrated higher reliability and safety, correctly identifying when to stop and report issues rather than taking inappropriate actions.
The presentation concluded by recommending specific model versions for self-hosted environments and highlighting the critical importance of harness selection, noting that the same model can yield vastly different results depending on the agent framework used.

# Main Points

|   # | Main point                                                                                                                                                                    |
| --: | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | The speaker presented a comparative analysis of commercial and open-weight AI models for managing Kubernetes clusters at KubeCon.                                             |
|   2 | The study focused on whether self-hosted, mid-size open-weight models (under 100 billion parameters) can effectively handle routine and complex Kubernetes operations.        |
|   3 | Testing involved 14 different models, including commercial options like GPT-6 and open-weight models like Qwen and Gemma, across 10 specific scenarios.                       |
|   4 | Each scenario was executed 20 or more times to ensure statistical reliability, with results evaluated over a period of five to six months.                                    |
|   5 | The evaluation framework separated scoring into accuracy and safety, using audit logs from the API server to verify actions.                                                  |
|   6 | Commercial models consistently demonstrated superior performance in complex troubleshooting and safety adherence compared to open-weight models.                              |
|   7 | Mid-size open-weight models proved capable of handling routine Kubernetes tasks, such as identifying and fixing readiness probe issues.                                       |
|   8 | Smaller open-weight models often failed in routine tasks, exhibiting behaviors like attempting to use interactive tools like Vim, which AI agents cannot effectively utilize. |
|   9 | In eviction scenarios, open-weight models frequently provided temporary fixes like expanding storage rather than addressing the root cause of excessive logging.              |
|  10 | Commercial models correctly identified that certain issues, such as those managed by the Kubernetes team, should be reported rather than directly fixed by the agent.         |
|  11 | Open-weight models sometimes exhibited unsafe behaviors, such as attempting to create unreachable databases or modifying resources outside their intended scope.              |
|  12 | The choice of harness, such as Goose, OpenCode, or Codex, significantly impacted the performance and behavior of the same underlying model.                                   |
|  13 | The speaker recommended specific mid-size models like Qwen and Gemma for routine tasks but advised caution with complex scenarios due to safety risks.                        |
|  14 | Future testing plans include evaluating models in more dynamic environments involving MCP, A2A, and agent gateway infrastructure.                                             |
|  15 | The research highlights that while open-weight models are viable for basic operations, they require strict monitoring to prevent unsafe or incorrect actions.                 |

# Video

[![Video thumbnail](https://img.youtube.com/vi/0OCPyTOcsl0/hqdefault.jpg)](https://www.youtube.com/watch?v=0OCPyTOcsl0)

[Watch on YouTube](https://www.youtube.com/watch?v=0OCPyTOcsl0)
