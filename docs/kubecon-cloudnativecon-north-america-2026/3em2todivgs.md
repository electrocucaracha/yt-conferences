---
layout: default
title: "Your Quickstart is Broken – AI Agents as Synthetic New Users - Aman Singh, Microsoft"
nav_order: 11
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "The speaker addresses the common issue where software tutorials become outdated or contain missing steps, leading to a poor user experience."
resource: "https://www.youtube.com/watch?v=3eM2toDIVGs"
youtube_stats:
  view_count: 0
  like_count: 2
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

The speaker addresses the common issue where software tutorials become outdated or contain missing steps, leading to a poor user experience.
To solve this, the team implemented an AI agent that acts as a synthetic beginner user, strictly following instructions within a repeatable Dev Container environment to identify gaps without attempting to fix them.
Using GitHub Copilot CLI and Playwright, the agent compares command outputs and screenshots against the guide using semantic comparison to account for dynamic data like timestamps.
This automated process successfully detected subtle documentation errors, such as incorrect data field references and missing wait commands, in projects like Grassi, Dapper Agents, and Radius.
The workflow runs weekly to file GitHub issues with evidence of failures, allowing maintainers to proactively fix broken user experiences before real users encounter them.

# Main Points

|   # | Main point                                                                                                                                            |
| --: | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | Developers often face discrepancies between software tutorials and actual screen outputs, leading to user frustration and abandonment.                |
|   2 | Maintainers of projects like Grassi prioritize user guides but struggle to manually test them repeatedly due to limited team resources.               |
|   3 | Common causes of broken user experiences include omitted intermediate steps, stale instructions after code changes, or unexpected dependency updates. |
|   4 | An AI agent is deployed to act as a synthetic new user, following instructions exactly as written to identify gaps without attempting fixes.          |
|   5 | The agent is explicitly instructed not to debug or fill in missing steps, ensuring it reports issues rather than hiding them.                         |
|   6 | Tutorials are packaged in dev containers to provide a repeatable environment with consistent dependencies and sample code.                            |
|   7 | GitHub Actions workflows utilize these dev containers to run the AI agent in the same environment as end users.                                       |
|   8 | The agent uses GitHub Copilot CLI to execute terminal commands and Playwright to control the browser for interaction.                                 |
|   9 | The agent captures command outputs and screenshots, comparing them against the examples provided in the user guide.                                   |
|  10 | A final report with a success or failure indicator is generated, and failures trigger the creation of a GitHub issue with linked evidence.            |
|  11 | The workflow runs weekly to proactively detect broken user experiences, allowing maintainers to focus on development.                                 |
|  12 | The agent performs semantic comparisons rather than exact character or pixel matching to account for dynamic elements like timestamps and IDs.        |
|  13 | One identified issue involved a command succeeding but displaying the wrong data field, causing missing values in the output.                         |
|  14 | Another issue was a missing wait command in the documentation, leaving users unsure how long to wait for results.                                     |
|  15 | This testing pattern was successfully applied to other CNCF projects, including Dapper agents and Radius.                                             |
|  16 | In Dapper agents, the agent detected a discrepancy where an API key was required despite documentation stating it was optional.                       |
|  17 | In Radius, the agent found that the actual dashboard flow did not match the steps described in the guide.                                             |
|  18 | The workflow is compatible with other agents like Cloud Code and Gemini CLI, but GitHub Copilot is used for its free access for CNCF maintainers.     |
|  19 | Maintainers are encouraged to request Copilot access and adopt this workflow to test tutorials before users encounter issues.                         |

# Video

[![Video thumbnail](https://img.youtube.com/vi/3eM2toDIVGs/hqdefault.jpg)](https://www.youtube.com/watch?v=3eM2toDIVGs)

[Watch on YouTube](https://www.youtube.com/watch?v=3eM2toDIVGs)
