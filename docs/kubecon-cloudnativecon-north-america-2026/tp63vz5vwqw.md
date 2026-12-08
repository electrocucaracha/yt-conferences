---
layout: default
title: "Built for What’s Next: Backstage’s Role in... Ben Lambert, Spotify & Aramis Sennyey, DoorDash"
nav_order: 92
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "This maintainer track talk at KubeCon, presented by Aramis from DoorDash and Ben from Spotify, outlines significant updates to the Backstage project, including reaching 4,500 adopters and 34.8k Git..."
resource: "https://www.youtube.com/watch?v=Tp63vZ5VWQw"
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

This maintainer track talk at KubeCon, presented by Aramis from DoorDash and Ben from Spotify, outlines significant updates to the Backstage project, including reaching 4,500 adopters and 34.8k GitHub stars.
The presentation highlights the release of Frontend System 1.0, which introduces a custom routing solution to reduce dependencies, support for the Standard Schema interface to decouple from Zod, and new Backstage UI components to facilitate the migration away from Material UI.
Core plugin improvements include the introduction of filter predicates for structured queries, substantial performance optimizations for large catalogs, and the replacement of the Nunchucks templating engine with Nunjitsu to eliminate the need for isolated VMs in the Scaffolder.
A major focus is on AI integration, featuring a new Catalog Model Extension API that provides structured metadata for agents, a new AI Resource kind for storing skills, rules, and plugins, and a CLI module that allows developers to sync these contextual resources locally to enhance AI coding assistants with specific organizational standards and API specifications.
Finally, the roadmap outlines upcoming features such as gated scaffolder workflows for approval-based automation, continued migration to Backstage UI, and a shift toward more stable, quarterly release cycles for core frameworks.

# Main Points

|   # | Main point                                                                                                          |
| --: | ------------------------------------------------------------------------------------------------------------------- |
|   1 | Backstage has reached 4,500 adopters, over 300 open source plugins, and 34,800 GitHub stars.                        |
|   2 | The community plugins repository contains over 250 packages managed by more than 90 workspace owners.               |
|   3 | A new Code Mods project area handles mechanical upgrade tasks like renamed imports and moved APIs.                  |
|   4 | Code Mods are paired with AI skills to assist with complex migrations, such as moving from MUI to Backstage UI.     |
|   5 | The new frontend system version 1.0 will be included in the next mainline release.                                  |
|   6 | Backstage is replacing its dependency on React Router with a custom routing solution using the browser history API. |
|   7 | Adapters for React Router V7 and TanStack are provided for plugins requiring advanced routing features.             |
|   8 | The framework is moving away from Zod to support the standard schema interface for configuration.                   |
|   9 | Redirects can now be managed via configuration files instead of JavaScript or JSX code.                             |
|  10 | Automatic breadcrumbing is built into page and sub-page blueprints to reduce navigation code maintenance.           |
|  11 | The nav item blueprint has been removed, with its configuration folded into page blueprints.                        |
|  12 | Internationalization workflows are improved with CLI commands for exporting and importing translations.             |
|  13 | React element interpolation is supported in translation messages for formatted text and links.                      |
|  14 | Page title and entity tab translations are being made locale-aware.                                                 |
|  15 | New Backstage UI components include combo boxes, date pickers, number fields, and multi-line text fields.           |
|  16 | Select and combo box components support infinite scrolling and asynchronous loading from servers.                   |
|  17 | TechDocs has received security fixes and support for the Zensical documentation engine.                             |
|  18 | Zensical is fully backward compatible with Material for MkDocs and can be enabled per component.                    |
|  19 | The scaffolder has moved from Nunchucks to Nunjitsu, a closed TypeScript interpreter.                               |
|  20 | This change removes the need for isolated VMs and Node snapshot configuration for template execution.               |
|  21 | Configurable task recovery allows scaffolder tasks to retry from a known good state after crashes.                  |
|  22 | Scaffolder templates can be listed, run, and dry-run as actions via MCP tools or the CLI.                           |
|  23 | Filter predicates provide a generic, config-first way to define structured query filters in the catalog.            |
|  24 | Database and query planner optimizations have made simple catalog queries 2 to 2.5 times faster.                    |
|  25 | Complex catalog queries are now 10 to 20 times faster due to recent performance improvements.                       |
|  26 | Support for DCR authentication in MCP servers has been removed in favor of stateless SIMD.                          |
|  27 | The catalog model extension API requires metadata when defining processing logic for annotations and kinds.         |
|  28 | A new MCP action allows agents to query the catalog model description and specific field details.                   |
|  29 | A new AI resource kind in the catalog encapsulates metadata for rules, skills, plugins, and marketplaces.           |
|  30 | MCP servers can be stored as API entities in the catalog for centralized browsing and governance.                   |
|  31 | The Backstage CLI is being modularized into separately installable modules with standalone capabilities.            |
|  32 | The CLI module AI syncs skills from the catalog to local environments for use by AI agents.                         |
|  33 | AI agents can pull API specs and documentation from the catalog to generate accurate code implementations.          |
|  34 | Gated scaffold workflows are planned to allow pausing template runs for external approvals or events.               |
|  35 | The release process will shift to quarterly releases for core frameworks while plugins release more frequently.     |

# Video

[![Video thumbnail](https://img.youtube.com/vi/Tp63vZ5VWQw/hqdefault.jpg)](https://www.youtube.com/watch?v=Tp63vZ5VWQw)

[Watch on YouTube](https://www.youtube.com/watch?v=Tp63vZ5VWQw)
