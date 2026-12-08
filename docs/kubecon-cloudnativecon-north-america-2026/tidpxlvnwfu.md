---
layout: default
title: "Maintaining at Agent Speed with Hive Commons - Andy Anderson, IBM Research"
nav_order: 284
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Andy Anderson from IBM Research introduces Hive Commons, a project focused on increasing AI productivity by combining human judgment with AI agents backed by verifiable proof."
resource: "https://www.youtube.com/watch?v=TidpxLvNwFU"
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

Andy Anderson from IBM Research introduces Hive Commons, a project focused on increasing AI productivity by combining human judgment with AI agents backed by verifiable proof.
The system operates as a fleet of co-maintainers that triage work, coordinate agents using the user’s own tools and entitlements, review changes, and enforce project rules while retaining project knowledge for iterative improvement.
A key component, Clanker, allows external contributors to perform work without needing GitHub credentials or deep project knowledge, functioning like a distributed task relay.
The architecture relies on three founding principles: using many short-lived agents, providing external project context for specific tasks, and maintaining deterministic bounds to ensure security and reliability.
Anderson highlights recent achievements, including CNCF sandbox status and the resolution of complex issues such as unclassified errors and daylight saving time adjustments, while inviting the audience to explore Hive Commons through its site and live demonstrations.

# Main Points

|   # | Main point                                                                                                                                                                             |
| --: | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | Hive Commons is an IBM Research project focused on increasing AI productivity by providing proof that AI agents complete work properly, efficiently, and correctly.                    |
|   2 | The system operates as a fleet of co-maintainers that multiply human judgment with AI agents, ensuring accountability and verified results.                                            |
|   3 | Hive Commons achieved CNCF sandbox status and works with various repositories to help build controlled AI agent co-maintainers.                                                        |
|   4 | The platform finds and triages project work, coordinates AI agents using the user's own tools, accounts, and entitlements, and reviews changes to enforce project rules.               |
|   5 | Project knowledge is retained and fed back into the system to allow agents to iterate and improve based on previous work.                                                              |
|   6 | Clanker, or Contributor Relay, allows external contributors to perform work on a project without needing GitHub credentials, recognized contributor status, or deep project knowledge. |
|   7 | Three founding principles guide the system: using many short-lived agents, applying external project context for specific tasks, and maintaining deterministic bounds.                 |
|   8 | The approach combines determinism and non-determinism, ensuring agents receive specific context for tasks and then cease operation to prevent long-running risks.                      |
|   9 | Clanker functions like a distributed work assignment system where agents perform tasks, and if they fail CI or reviews, the work is reassigned or redone.                              |
|  10 | If an agent goes offline or breaches security measures, the system can quarantine the agent and adopt its work to ensure continuity.                                                   |
|  11 | Recent statistics indicate that over 8,300 items were processed, with 57 referencing named CVEs, and the system autonomously detected daylight saving time changes.                    |
|  12 | Hive Commons organizes projects into different lifecycle aspects, including Spotlight for discovery, Newest for experimentation, and Spec for specification and implementation.        |
|  13 | The system successfully co-maintained complex issues, such as unclassified errors and source code splitting, without requiring human weekend work.                                     |
|  14 | Users can request access to Hive infrastructure at hivecommons.dev or watch live demonstrations on Twitch to see the system maintaining itself.                                        |

# Video

[![Video thumbnail](https://img.youtube.com/vi/TidpxLvNwFU/hqdefault.jpg)](https://www.youtube.com/watch?v=TidpxLvNwFU)

[Watch on YouTube](https://www.youtube.com/watch?v=TidpxLvNwFU)
