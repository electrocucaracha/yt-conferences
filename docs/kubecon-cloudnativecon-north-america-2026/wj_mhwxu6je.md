---
layout: default
title: "How We Are Enabling Feature Flagging At Scale - Juan Bernal, CVS Health"
nav_order: 103
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Juan Bernal from CVS Health presents how the company overcame feature flagging fragmentation and high vendor costs by building an open-source solution called Flag Controller."
resource: "https://www.youtube.com/watch?v=wJ_mhwXU6JE"
youtube_stats:
  view_count: 0
  like_count: 5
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

Juan Bernal from CVS Health presents how the company overcame feature flagging fragmentation and high vendor costs by building an open-source solution called Flag Controller.
This self-hostable control plane is built on the OpenFeature standard and utilizes the Flagd evaluation engine to provide consistent, high-speed flag management across diverse programming languages and frameworks.
The platform addresses previous internal inefficiencies, such as managing flags via spreadsheets, by offering an intuitive user interface for creating complex targeting rules, reusable segments, and time-based conditions, while maintaining a full audit trail for transparency.
CVS Health has successfully adopted this tool internally, with over 60 teams using it to handle up to 390 million flag evaluations per day, demonstrating its ability to support large-scale, high-volume operations.
By releasing Flag Controller as open source, CVS Health aims to provide the community with a vendor-neutral, fully self-hostable alternative that eliminates paywalls and allows for flexible authentication and deployment strategies.

# Main Points

|   # | Main point                                                                                                                                                                                               |
| --: | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | CVS Health built an open-source feature flagging platform to address tool fragmentation, vendor seat limitations, and the inefficiency of managing flags via spreadsheets and chat tickets.              |
|   2 | The platform is built on the OpenFeature standard, a CNCF incubating project, to ensure consistent evaluation behavior, low-friction migration, and broad compatibility across languages and frameworks. |
|   3 | Key architectural components include a control plane UI built with the Carbon Design System, a FastAPI backend using Drizzle, and the Flagd evaluation engine for high-volume flag processing.           |
|   4 | The system supports advanced targeting features such as context-based conditions, reusable segments, time-based rules, and gradual weighted rollouts to manage feature delivery.                         |
|   5 | CVS Health currently uses the platform internally, with over 60 teams adopting it and peaking at approximately 390 million flag evaluations per 24-hour period.                                          |
|   6 | The project was open-sourced as Flag Controller, a self-hostable control plane that includes full documentation, Swagger API docs, and a complete audit trail for all changes.                           |
|   7 | Authentication and permissions are managed via Better Auth, allowing for team-based access controls and flexible provider integration for different organizational needs.                                |
|   8 | The platform supports real-time flag updates through OpenFeature SDKs, such as React hooks, or server-side evaluation depending on the application architecture.                                         |
|   9 | While Flag Controller currently lacks automated stale flag detection, the team is exploring AI-driven solutions to identify unused or outdated flags based on evaluation data.                           |
|  10 | The open-source model aims to improve transparency, attract community contributors, and provide a vendor-neutral solution that avoids open-core paywalls for the full stack.                             |
|  11 | Future development plans include enhancing flag promotion workflows to ensure consistency across environments and improving the configurability of environment-specific policies.                        |

# Video

[![Video thumbnail](https://img.youtube.com/vi/wJ_mhwXU6JE/hqdefault.jpg)](https://www.youtube.com/watch?v=wJ_mhwXU6JE)

[Watch on YouTube](https://www.youtube.com/watch?v=wJ_mhwXU6JE)
