---
layout: default
title: "Zero to Maintainer in 45 Days: An AI-Assisted Migration of a CNCF... Jeff Spahr, Capital One"
nav_order: 188
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "A director of software engineering at Capital One, who is not a front-end developer, undertook a 45-day AI-assisted migration of the KubeFlow Pipelines legacy front end to eliminate security vulner..."
resource: "https://www.youtube.com/watch?v=8NTIp0EP5iA"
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

A director of software engineering at Capital One, who is not a frontend developer, undertook a 45-day AI-assisted migration of the KubeFlow Pipelines legacy frontend to eliminate security vulnerabilities.
Starting with basic dependency updates, he faced significant challenges including deprecated libraries like Create React App and Jest, which he resolved by leveraging AI agents to replace the entire UI testing framework.
To build confidence in the AI-generated code, he implemented rigorous validation strategies, including increasing test coverage and creating a custom pixel-by-pixel visual comparison tool to detect regressions that standard tests missed.
This approach allowed him to successfully merge a massive pull request removing over 145,000 lines of code, eventually leading to his appointment as a frontend approver and later a full maintainer of the project.
The journey highlighted how AI tools can enable non-specialists to solve complex, long-standing technical debt, while also demonstrating the importance of community trust, continuous validation, and the evolving nature of AI capabilities in software development.

# Main Points

|   # | Main point                                                                                                                                                                   |
| --: | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | The speaker initiated an AI-assisted migration of the KubeFlow Pipelines legacy frontend to eliminate security vulnerabilities.                                              |
|   2 | Initial investigation revealed that Dependabot was running on GitHub defaults while an old Renovate configuration had been disabled in 2022.                                 |
|   3 | The project faced significant technical debt, including deprecated dependencies like 'request' and the deprecated Create React App framework.                                |
|   4 | The speaker leveraged AI tools to handle complex UI testing framework replacements and dependency updates that would have previously required hiring specialized developers. |
|   5 | Confidence in AI-generated code was built by obtaining feedback from subject matter experts and increasing test coverage before making changes.                              |
|   6 | A custom visual comparison tool was developed to detect pixel-level regressions that standard unit tests failed to catch.                                                    |
|   7 | A major pull request replaced deprecated components and testing frameworks, resulting in a net reduction of over 20,000 lines of code.                                       |
|   8 | Community collaboration increased as contributors from Red Hat joined the effort, allowing the speaker to transition from a solo contributor to a reviewer.                  |
|   9 | The speaker was granted frontend approver status on February 23, enabling them to merge changes and accelerate the project's progress.                                       |
|  10 | Significant effort was dedicated to fixing flaky CI tests and reducing build times, which improved the overall development experience.                                       |
|  11 | The speaker was officially made a maintainer of KubeFlow Pipelines on July 28 after building sufficient trust with the existing team.                                        |
|  12 | The project expanded to include backend API, SDK, and GitHub security advisory work beyond the initial frontend scope.                                                       |
|  13 | The speaker achieved approximately 2,000 commits and 600 authored pull requests in 2026, demonstrating high productivity.                                                    |
|  14 | A new modern UI with dark mode support is currently in development to address long-standing user requests for visual improvements.                                           |
|  15 | The speaker advises new contributors to attend community meetings to establish trust and demonstrate they are real, engaged individuals.                                     |
|  16 | Token spend was managed using $20 monthly plans for AI models, switching between providers like Anthropic and OpenAI as needed.                                              |
|  17 | The core takeaway is that AI tools enable individuals to solve complex, previously insurmountable technical debt without specialized domain expertise.                       |

# Video

[![Video thumbnail](https://img.youtube.com/vi/8NTIp0EP5iA/hqdefault.jpg)](https://www.youtube.com/watch?v=8NTIp0EP5iA)

[Watch on YouTube](https://www.youtube.com/watch?v=8NTIp0EP5iA)
