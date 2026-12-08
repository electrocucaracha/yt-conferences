---
layout: default
title: "The Prompt Layer: What Platform Engineering Has to Own Next - Atulpriya Sharma, Improving"
nav_order: 162
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: 'Atul Priya Sharma argues that platform engineering teams must evolve beyond merely providing AI tools and gateways to owning a new "prompt layer" that abstracts decision-making from developers.'
resource: "https://www.youtube.com/watch?v=vZ64Kfk-f0U"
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

Atul Priya Sharma argues that platform engineering teams must evolve beyond merely providing AI tools and gateways to owning a new "prompt layer" that abstracts decision-making from developers.
Using a restaurant analogy, he explains that just as chefs should focus on cooking without worrying about supply chain logistics, developers should focus on coding without deciding which AI models to use or managing token budgets.
The speaker identifies five core components of this prompt layer: capability interfaces, context templates, token governance, agent permissions, and observability.
By defining specific capabilities like code review or document summarization, platform teams can assign appropriate models, enforce security policies, and manage costs, thereby reducing cognitive load and ensuring consistent, secure AI usage.
Sharma concludes that organizations should shift from asking developers which tools they use to identifying the specific capabilities they need, allowing the platform to standardize and govern the underlying AI infrastructure.

# Main Points

|   # | Main point                                                                                                                                                                |
| --: | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | The speaker recommends The Pie Pizzeria in Salt Lake City for its simple ordering process, which serves as an analogy for developer experience.                           |
|   2 | Developers should focus on creating code without worrying about infrastructure details, similar to how chefs focus on making pizza without managing supply chains.        |
|   3 | Platform engineering teams should own the "prompt layer" to abstract AI complexities from developers.                                                                     |
|   4 | Platforms originated from the need to standardize processes, reduce maintenance issues, and eliminate repetitive decision-making for teams.                               |
|   5 | The platform white paper defines a platform as having an interface for developers and capabilities that abstract infrastructure providers.                                |
|   6 | Many organizations restrict AI model access to a few options, but this often lacks clear ownership or capability-based reasoning.                                         |
|   7 | Surveys indicate that a significant portion of developers use AI tools assigned by IT or platform teams rather than choosing freely.                                      |
|   8 | Existing AI infrastructure solutions like GPU scheduling and model serving are mature, but developers still face cognitive load in selecting models and managing prompts. |
|   9 | AI gateways can enforce standards but cannot decide what those standards should be; platform teams must define the standards first.                                       |
|  10 | AI models are non-deterministic, so platform teams must control boundaries, inputs, and outputs rather than relying on model consistency.                                 |
|  11 | The prompt layer consists of five components: capability interface, context templates, token governance, agent permissions, and observability.                            |
|  12 | The capability interface allows developers to request specific tasks like code review without needing to know the underlying model or configuration.                      |
|  13 | Platform teams should own evaluations to ensure that background model changes do not negatively impact output quality.                                                    |
|  14 | Context templates use allow lists to filter sensitive data, such as secrets, from prompts before they reach the LLM.                                                      |
|  15 | Token governance should assign budgets to specific capabilities rather than individual users or API keys to align with business value.                                    |
|  16 | Agent permissions must be governed outside of prompts using policy engines to prevent unauthorized actions like accessing secrets.                                        |
|  17 | Observability tools like OpenTelemetry should track AI calls, linking them to capability owners and policy decisions for full traceability.                               |
|  18 | A demo comparing a playground without a prompt layer to an assistant with one showed that the prompt layer successfully blocked secret files from being processed.        |
|  19 | The prompt layer is not a new product but a strategic use of existing tools like LiteLLM, Kibernetes, and Jaeger.                                                         |
|  20 | Organizations should identify developer capabilities, such as code review or document summarization, and assign models, budgets, and contexts to them.                    |
|  21 | An AI maturity model suggests that most teams are at stage one, choosing tools individually, while the prompt layer represents stages three and four.                     |
|  22 | The key takeaway is to define a capability list and assign ownership, ensuring developers interact with capabilities rather than raw tools.                               |

# Video

[![Video thumbnail](https://img.youtube.com/vi/vZ64Kfk-f0U/hqdefault.jpg)](https://www.youtube.com/watch?v=vZ64Kfk-f0U)

[Watch on YouTube](https://www.youtube.com/watch?v=vZ64Kfk-f0U)
