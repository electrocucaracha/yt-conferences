---
layout: default
title: "Git, APIs, and Kubernetes: Where Should Platform Configuration Live - Panel"
nav_order: 379
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "This panel discussion, moderated by Karuna from Heroku, explores the optimal locations and management strategies for platform configuration, featuring insights from Jasper Jørgensen of Config Hub, ..."
resource: "https://www.youtube.com/watch?v=CtVTV2Mwh70"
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

This panel discussion, moderated by Karuna from Heroku, explores the optimal locations and management strategies for platform configuration, featuring insights from Jasper Jørgensen of Config Hub, Joe Cutner of Salesforce, and Rishab from Heroku.
The speakers debate the trade-offs between storing configuration in version control (GitOps) versus databases or APIs, highlighting that while GitOps offers lightweight validation and auditability, it often creates friction for developers and struggles with ephemeral environments.
Joe Cutner explains that Salesforce shifted from a platform-centric GitOps model to a service-owner-centric approach to improve developer experience, acknowledging that multiple sources of truth are inevitable in complex systems.
Rishab emphasizes the importance of API-based configuration for platform operators to enable auditability and streamlined deployment of complex platform releases, while Jasper advocates for a dedicated configuration system that allows for faster, lower-blast-radius changes and easier experimentation.
The discussion concludes with a consensus that the choice of configuration storage depends heavily on specific organizational needs, such as the balance between developer velocity, operational control, and the ability to quickly roll out security patches.

# Main Points

|   # | Main point                                                                                                                                                                 |
| --: | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | Karuna moderates a panel on configuration management, noting her background in Heroku runtime control plane and observability.                                             |
|   2 | Jasper Jørgensen of Config Hub argues for separating configuration from code to enable faster changes and specialized tooling.                                             |
|   3 | Joe Cutner of Salesforce Hyperforce explains that their platform uses service-owner-centric GitOps, accepting multiple sources of truth to improve developer experience.   |
|   4 | Rishab from Heroku emphasizes that storing configuration in APIs enables auditability and allows platform teams to collate components for integrated releases and testing. |
|   5 | An audience member describes a complex setup with default, global, and per-customer override branches in Git, which creates reasoning challenges for developers.           |
|   6 | Joe Cutner suggests adopting a goal-seeking model where the platform applies intent, while maintaining visibility into the actual running state.                           |
|   7 | Jasper warns against over-abstraction in configuration management, as it can remove future optionality and make troubleshooting difficult.                                 |
|   8 | Rishab notes that generating artifacts in CI provides necessary control and auditability for production deployments, unlike runtime rendering.                             |
|   9 | Karuna highlights a paradigm shift where AI agents interacting with platforms require new approaches to configuration validation and management.                           |
|  10 | Joe Cutner reports that GitOps has led to a surge in pull requests, making CI validation fragile when editing configuration documents directly.                            |
|  11 | An audience member questions the viability of GitOps for highly ephemeral environments, such as customer sandboxes that change rapidly.                                    |
|  12 | Joe Cutner shares that using GitOps for ephemeral dev environments caused significant delays, leading them to embrace distributed sources of truth and visibility tools.   |
|  13 | Jasper explains that Config Hub uses a database-backed approach to enable fast preview environments where users can experiment with configuration changes directly.        |
|  14 | Rishab describes Heroku's automated process for rolling out stack image patches and using node drift detection to address vulnerabilities quickly.                         |
|  15 | Joe Cutner notes that internal developer platforms have more control over services and can run integration tests, unlike commercial platforms serving external customers.  |
|  16 | An audience member advocates for separating configuration from application code to prevent developers from mistakenly assuming they deploy together.                       |
|  17 | Another audience member argues that keeping configuration with application code reduces cognitive load and friction for developers compared to separate repositories.      |

# Video

[![Video thumbnail](https://img.youtube.com/vi/CtVTV2Mwh70/hqdefault.jpg)](https://www.youtube.com/watch?v=CtVTV2Mwh70)

[Watch on YouTube](https://www.youtube.com/watch?v=CtVTV2Mwh70)
