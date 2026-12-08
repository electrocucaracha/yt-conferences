---
layout: default
title: "Cedar Authorization with Incomplete Information - John Kastner, AWS"
nav_order: 307
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "John, an applied scientist at AWS and maintainer of the Cedar policy language, presents a deep dive into a new feature that enables authorization with incomplete information through partial evaluat..."
resource: "https://www.youtube.com/watch?v=FQZ7EeNiMAU"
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

John, an applied scientist at AWS and maintainer of the Cedar policy language, presents a deep dive into a new feature that enables authorization with incomplete information through partial evaluation.
He explains that Cedar is designed to be expressive, fast, safe, and analyzable, and demonstrates its utility in an AI assistant scenario where policies determine if an agent can send emails based on recipient and content.
By using partial evaluation, the system can leave certain variables, such as user approval, unknown initially; if existing policies allow the action without needing that missing information, the request is approved immediately, preventing unnecessary decision fatigue for human reviewers.
Conversely, if the known information is insufficient to reach a decision, the system generates residual policies that specify exactly what additional data is required, allowing the application to fetch only the necessary expensive information, such as database queries or service calls, before making a final allow or deny decision.
This approach optimizes performance by deferring costly operations until they are strictly needed to resolve the authorization request.

# Main Points

|   # | Main point                                                                                                                                                   |
| --: | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
|   1 | John is an applied scientist at AWS and a maintainer of the Cedar Policy Language.                                                                           |
|   2 | The presentation focuses on a specific Cedar feature: authorization with incomplete information using partial evaluation.                                    |
|   3 | Cedar is an authorization policy language designed to decide who can perform what actions on which resources.                                                |
|   4 | The language is built on four key principles: expressiveness, speed, safety, and analyzability.                                                              |
|   5 | A primary use case involves an AI assistant performing actions, such as sending emails, on behalf of a user.                                                 |
|   6 | Policies can define rules allowing actions for team members, denying actions for confidential content, or requiring human approval for other cases.          |
|   7 | Traditional authorization may require human approval even when other policies already allow the action, leading to decision fatigue.                         |
|   8 | Partial evaluation allows leaving parts of the authorization request unknown initially to optimize the decision process.                                     |
|   9 | If existing policies provide a sufficient allow or deny decision without needing the unknown information, the system can proceed without human intervention. |
|  10 | When policies do not resolve the request, the system generates residual policies that specify exactly what missing information is needed.                    |
|  11 | This approach enables the system to fetch only the minimum amount of expensive or delayed information required to reach a concrete decision.                 |
|  12 | Partial evaluation is useful for deferring expensive operations like database queries or external service calls until they are strictly necessary.           |
|  13 | The technique applies broadly to any scenario where information is costly to obtain ahead of time.                                                           |
|  14 | The Cedar team invites the audience to their kiosk, MCP server analysis talks, and weekly community meetings for further discussion.                         |

# Video

[![Video thumbnail](https://img.youtube.com/vi/FQZ7EeNiMAU/hqdefault.jpg)](https://www.youtube.com/watch?v=FQZ7EeNiMAU)

[Watch on YouTube](https://www.youtube.com/watch?v=FQZ7EeNiMAU)
