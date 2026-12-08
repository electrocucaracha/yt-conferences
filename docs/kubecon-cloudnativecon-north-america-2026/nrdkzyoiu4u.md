---
layout: default
title: "KitOps: The Whole Kit for AI Agents - Gorkem Ercan, Jozu"
nav_order: 299
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Gorkem introduces KTops, a tool that organizes AI agent components into distinct layers, including prompts, MCP servers packaged as MCPB bundles, and optional code."
resource: "https://www.youtube.com/watch?v=nRdKzyOiU4U"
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

Gorkem introduces KTops, a tool that organizes AI agent components into distinct layers, including prompts, MCP servers packaged as MCPB bundles, and optional code.
The system utilizes an agent definition to tie these elements together, specifying the execution framework, included modules, and necessary requirements such as secrets or environment variables.
An extended init command automatically detects these components and generates a kit file, which functions similarly to a Dockerfile by instructing the CLI on how to package the agent.
This approach allows users to compose and store complete agents in OCI registries, enabling retrieval and management using standard tools like crane and cosine.
The project is available at kitabs.org, with further demonstrations scheduled at the project pavilion and the Jozu booth.

# Main Points

|   # | Main point                                                                                                |
| --: | --------------------------------------------------------------------------------------------------------- |
|   1 | The speaker, Gorkem, is the creator of the K T ops version being presented.                               |
|   2 | Prompts have been added as a distinct layer in the system.                                                |
|   3 | MCP servers are packaged into MCPB bundles and stored byte by byte in OCI artifacts.                      |
|   4 | Code remains an optional component that can be shipped alongside agents.                                  |
|   5 | An agent definition ties together prompts, MCP servers, and other components.                             |
|   6 | The model is now an optional piece of the agent configuration.                                            |
|   7 | The init command has been extended to find skills, bundles, and MCP bundles.                              |
|   8 | The init command generates a kit file that instructs the CLI on what to package.                          |
|   9 | A kit file functions similarly to a Dockerfile for defining agent composition.                            |
|  10 | Users can compose prompts, MCP servers, and agent definitions to create custom agents.                    |
|  11 | The agent definition includes a framework field specifying the harness running the agent.                 |
|  12 | The framework can be a custom harness, Cloud Code, or other tools.                                        |
|  13 | The includes section lists modules such as MCP servers, skills, and policies.                             |
|  14 | Modules have specific types defined within the agent definition.                                          |
|  15 | The needs section specifies requirements like secrets, OIDC, authentication, and environment variables.   |
|  16 | The specification is neutral and available in the GitHub repository.                                      |
|  17 | The agent definition can exist as a separate YAML file or as an agent block in the kit file.              |
|  18 | A demo shows a support agent using Cloud Code with a .cloud folder and MCP JSON.                          |
|  19 | The MCP JSON defines two servers: a local one and a remote one.                                           |
|  20 | Running the init command generates a kit file with an include section referencing MCP servers and skills. |
|  21 | The needs section in the generated kit file lists required dependencies.                                  |
|  22 | The packaged agent can be pushed to a remote OCI registry.                                                |
|  23 | The packaging tags the entire agent rather than individual pieces.                                        |
|  24 | A single location allows retrieval of agents and use of tools like crane and cosine.                      |
|  25 | The project site is kitabs.org.                                                                           |
|  26 | The project will be present at the pavilion on Tuesday.                                                   |
|  27 | The speaker can be found at the Jozu booth.                                                               |

# Video

[![Video thumbnail](https://img.youtube.com/vi/nRdKzyOiU4U/hqdefault.jpg)](https://www.youtube.com/watch?v=nRdKzyOiU4U)

[Watch on YouTube](https://www.youtube.com/watch?v=nRdKzyOiU4U)
