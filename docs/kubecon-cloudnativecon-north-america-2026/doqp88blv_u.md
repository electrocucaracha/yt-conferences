---
layout: default
title: "Secure Your Agents in 5 Minutes: Durable Execution with Cadence - Diana Zawadzki, Uber"
nav_order: 289
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Diana from Uber’s Cadence team explains how the open-source framework applies traditional durability principles to the agentic economy, ensuring that long-running AI tasks can recover from crashes ..."
resource: "https://www.youtube.com/watch?v=DOQp88blv_U"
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

Diana from Uber’s Cadence team explains how the open-source framework applies traditional durability principles to the agentic economy, ensuring that long-running AI tasks can recover from crashes or worker failures without repeating completed work.
By treating agent steps as discrete activities within a workflow, Cadence records progress and allows new workers to resume exactly where a previous one left off, effectively turning system crashes into pauses rather than resets.
The presentation highlights key capabilities such as automatic retries for API errors, human-in-the-loop steering via signals, and the ability to coordinate multiple agents through child workflows, all while providing deep observability into each step’s input and output.
A live case study of an on-call agent deployed at Uber demonstrates these features by successfully recovering from intentional failures, including rate limits and HTTP 500 errors, and resuming after worker termination to complete a detailed error report.
To implement this durability, developers must define the order of activities, orchestrate them within a workflow, and run the agents via workers, with support for integrating various AI SDKs.

# Main Points

|   # | Main point                                                                                                                                          |
| --: | --------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | Cadence is an open-source workflow engine built at Uber that tracks job progress to ensure durability in agentic systems.                           |
|   2 | The system treats crashes as pauses rather than resets, allowing agents to resume from saved progress instead of repeating completed work.          |
|   3 | Workers are processes that execute code, while the workflow records progress and schedules the next steps for execution.                            |
|   4 | Activities represent individual model or tool calls that can fail independently, enabling other workers to pick up where a stopped worker left off. |
|   5 | Cadence supports recovering from various failures such as API rate limits, HTTP 503 errors, and waiting for human review.                           |
|   6 | Users can steer ongoing workflows by fixing and rewinding to the last viable step before an agent made a mutation.                                  |
|   7 | Agents can coordinate by spawning child workflows, which streamlines activity and provides observability into each step's input and output.         |
|   8 | The system includes human-in-the-loop signal integration to allow users to steer and work with the agent during execution.                          |
|   9 | A live case study at Uber involves an on-call agent that traces logs, drafts error reports, and waits for human review before saving.               |
|  10 | The workflow successfully recovers from intentional failures like rate limit errors and HTTP 500 status codes through automatic retries.            |
|  11 | The system allows users to kill active workers, and the run resumes from saved progress once the worker is restarted.                               |
|  12 | Building durable agents requires defining the order of activities by wrapping model and tool calls in separate activity methods.                    |
|  13 | The second step involves orchestrating these split activities within a workflow to manage the sequence of operations.                               |
|  14 | The third step requires running the agents via a worker process to execute the defined workflow.                                                    |
|  15 | Developers can integrate Cadence with various AI SDKs, including those from OpenAI, Google, and Claude, to implement these durable patterns.        |

# Video

[![Video thumbnail](https://img.youtube.com/vi/DOQp88blv_U/hqdefault.jpg)](https://www.youtube.com/watch?v=DOQp88blv_U)

[Watch on YouTube](https://www.youtube.com/watch?v=DOQp88blv_U)
