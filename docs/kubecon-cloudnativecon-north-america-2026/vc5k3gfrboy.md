---
layout: default
title: "I Built an AI Running Coach: A Personal kagent Agent in Production - Adam Gordon Bell, Pulumi"
nav_order: 175
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "The speaker, a software engineer, built a personalized AI running coach to improve his fitness and beat his friend Malcolm in a 30k ultramarathon."
resource: "https://www.youtube.com/watch?v=vc5k3GFRBoY"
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

The speaker, a software engineer, built a personalized AI running coach to improve his fitness and beat his friend Malcolm in a 30k ultramarathon.
After losing to Malcolm by seven minutes in 2025, he decided to train consistently over the entire year using an AI agent named "Momentum," which he deployed on Kubernetes using the K Agent framework.
The system integrates data from his Coros watch and Peloton treadmill—scraping the latter via a custom solution due to lack of API access—and interacts with him through Slack to provide daily training plans, post-run feedback, and motivational nudges.
By leveraging a heart-rate zone-based training strategy and maintaining a single, persistent agent session with custom memory compaction, the coach helped him significantly increase his running consistency and weekly mileage.
Ultimately, the speaker successfully beat Malcolm’s previous time by 11 minutes in the 2026 race, demonstrating the effectiveness of building tailored, agentic applications for personal goals.

# Main Points

|   # | Main point                                                                                                                                               |
| --: | -------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | The speaker built an AI running coach to beat a friend named Malcolm in a race after losing by seven minutes the previous year.                          |
|   2 | The goal was to maintain consistent training momentum over a full year rather than just a summer, using a simple heart rate zone-based strategy.         |
|   3 | Data collection involved a Coros watch for trail runs and scraping Peloton data via a JWT token because Peloton lacks a public API.                      |
|   4 | The initial version used AWS Lambda, Strava webhooks, and DynamoDB, but it was brittle and lacked agentic flexibility.                                   |
|   5 | The system was migrated to K Agent, a CNCF sandbox project, which allows defining the agent as a Kubernetes resource with a built-in UI.                 |
|   6 | The agent uses the GLM Flash model via OpenRouter and interacts with MCP tools to access run data stored in Postgres.                                    |
|   7 | Key context files include a system prompt for coaching rules, a plan.md for the yearly schedule, and an athlete.md for personal health notes.            |
|   8 | The Agent-to-Agent protocol enables external events like Strava hooks and cron jobs to post messages directly into the ongoing agent session.            |
|   9 | Deterministic code is preferred for data processing and scraping to reduce complexity, while the agent handles coaching logic and feedback.              |
|  10 | A custom compaction rule summarizes long session history into key points like recent training and body signals to manage context window limits.          |
|  11 | The agent writes to the athlete.md file to remember injuries or important changes, acting as a persistent memory store.                                  |
|  12 | User interaction happens primarily through Slack, where the agent provides morning schedules and post-run feedback.                                      |
|  13 | The speaker discovered that watching TV shows like Stranger Things on the treadmill improved consistency by making runs less intense and more enjoyable. |
|  14 | The agent adapted its motivation strategy to leverage the speaker's interest in the show, shifting from competitive pressure to entertainment.           |
|  15 | Metrics showed a significant increase in weekly running minutes and consistency, with weeks containing three or more runs nearly doubling.               |
|  16 | The speaker successfully beat Malcolm's previous time of 4:41 by finishing the 30k race in 4:30, despite course changes adding elevation.                |
|  17 | The project demonstrates the value of building personalized agentic applications for specific needs using tools like K Agent and Pulumi.                 |
|  18 | Infrastructure is managed with Pulumi on OVH Cloud to keep costs low, and the model is chosen for affordability.                                         |
|  19 | The speaker recommends building personal tools for tasks like meal planning or FinOps to leverage current agentic capabilities.                          |
|  20 | Future plans include training for a 43k race and adding strength training advice to the coaching program.                                                |
|  21 | Cost concerns were minimal due to using cheap open-source models via OpenRouter, though session-based agents are more expensive than discrete calls.     |

# Video

[![Video thumbnail](https://img.youtube.com/vi/vc5k3GFRBoY/hqdefault.jpg)](https://www.youtube.com/watch?v=vc5k3GFRBoY)

[Watch on YouTube](https://www.youtube.com/watch?v=vc5k3GFRBoY)
