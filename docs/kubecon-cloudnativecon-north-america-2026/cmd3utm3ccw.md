---
layout: default
title: "From Vibe to Live: Building for the Real World - Trey Caliva & David Biel"
nav_order: 331
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "David Beiel, a non-technical business development director, and Trey Khaliva, a cloud security engineer, presented a case study on how a cabinet maker with no engineering background successfully sh..."
resource: "https://www.youtube.com/watch?v=Cmd3utM3cCw"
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

David Beiel, a non-technical business development director, and Trey Khaliva, a cloud security engineer, presented a case study on how a cabinet maker with no engineering background successfully shipped production software using AI-assisted "vibe coding." By leveraging a $200 subscription and working in "two-pint sprints," they built a site, forms, and backend workflows that previously would have cost thousands of dollars, demonstrating that non-engineers can now create complex digital assets.
The presentation highlighted critical security and operational risks, such as leaked API keys and open database rules, which often arise when beginners lack foundational knowledge of concepts like CI/CD and observability.
To address these challenges, the speakers proposed a framework of guardrails including "skills" (markdown-based instructions), "hooks" (enforcement scripts), and MCP server permissions to ensure safe, governed deployment.
They argued that organizations should not restrict non-technical users from building software but instead provide structured, secure pathways that empower employees to innovate while maintaining enterprise-grade security and reliability standards.

# Main Points

|   # | Main point                                                                                                                                                                                            |
| --: | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | David Beiel, a non-engineer and former teacher, successfully built and deployed software for his family's dental cabinet business using AI assistance.                                                |
|   2 | The project cost approximately $200 for a Claude subscription, offering a significant return on investment compared to the $5,000 to $10,000 cost of traditional web development.                     |
|   3 | The development process involved "two pint sprints," where David and cloud architect Trey Khaliva worked together for about 80 hours to move from prompts to production.                              |
|   4 | The application stack includes Firebase Hosting, Cloud Functions, Firestore, and Firebase Auth, chosen for their serverless nature and ease of management for non-experts.                            |
|   5 | A key challenge was understanding deployment concepts like CI/CD, which David initially did not know, requiring guidance to implement GitHub Actions for automated deployments.                       |
|   6 | Security risks identified include open database rules, unauthenticated endpoints, and the accidental pasting of API keys into chat history, which leads to secret leakage.                            |
|   7 | Observability was implemented quickly using AI to set up uptime checks and alerting via Telegram to ensure the site remained live.                                                                    |
|   8 | The presentation advocates for embedding expert advice into the AI's context window using "skills," which are Markdown files containing platform, delivery, security, and observability instructions. |
|   9 | Skills can be distributed through shared repositories or governed catalogs to ensure consistent best practices across an organization.                                                                |
|  10 | Hooks" are used to enforce security measures by running scripts that detect secrets in prompts and destroy sessions if sensitive data is pasted.                                                      |
|  11 | MCP servers allow for granular control over AI actions, such as denying direct deployment commands to prevent unauthorized production changes.                                                        |
|  12 | The approach addresses "shadow IT" by encouraging non-technical employees to build solutions while providing guardrails to ensure safety and compliance.                                              |
|  13 | The success of this model relies on the underlying open-source infrastructure provided by the Cloud Native Computing Foundation (CNCF).                                                               |
|  14 | Organizations should remember the perspective of beginners and use tools like skills to lower the barrier to entry for software creation.                                                             |
|  15 | As users gain confidence, their projects will grow in complexity, making the implementation of robust guardrails and security checks increasingly critical.                                           |
|  16 | The presenters emphasize that while AI enables rapid development, human oversight is necessary to catch errors and maintain security standards.                                                       |

# Video

[![Video thumbnail](https://img.youtube.com/vi/Cmd3utM3cCw/hqdefault.jpg)](https://www.youtube.com/watch?v=Cmd3utM3cCw)

[Watch on YouTube](https://www.youtube.com/watch?v=Cmd3utM3cCw)
