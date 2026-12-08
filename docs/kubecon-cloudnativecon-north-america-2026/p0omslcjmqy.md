---
layout: default
title: "Falco Never Flies Alone: Runtime... Leonardo Grasso, Sysdig & Alessandro Cannarella, vCluster Labs"
nav_order: 78
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Falco, a CNCF-graduated runtime security tool, celebrated its 10th anniversary by focusing on core consolidation and the development of a comprehensive ecosystem."
resource: "https://www.youtube.com/watch?v=p0OmSLcJMqY"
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

Falco, a CNCF-graduated runtime security tool, celebrated its 10th anniversary by focusing on core consolidation and the development of a comprehensive ecosystem.
The project introduced the Falco Expert initiative, which utilizes AI agents and a structured knowledge base to simplify codebase navigation and contribution, alongside new experimental features like Prempt for AI coding agent security.
Significant updates were released for the Falco Operator, which now centralizes registry authentication and introduces artifact management for improved scalability and safety in Kubernetes environments.
Additionally, Falco Sidekick v3 was announced as a complete rewrite featuring a built-in UI, live configuration via API, and robust pipeline management for routing security events to various observability and alerting tools.
The maintainers emphasized that Falco is now an ecosystem comprising the core engine, the operator, Sidekick, and Talon, inviting the community to contribute to these sub-projects to ensure their continued development and stability.

# Main Points

|   # | Main point                                                                                                                                            |
| --: | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | Falco is a runtime security tool that detects threats by tracing Linux kernel syscalls using eBPF probes or kernel modules.                           |
|   2 | The system uses a plugin architecture to enrich events with metadata from sources like container runtimes and Kubernetes.                             |
|   3 | A rule engine processes events against user-defined policies written in a simple filter language within YAML files.                                   |
|   4 | Falco celebrated its 10th anniversary in 2024, marking its graduation from the CNCF sandbox to an incubating project.                                 |
|   5 | Recent core updates include the removal of legacy BPF support and the introduction of expressive language constructs like one of, any of, and all of. |
|   6 | The capture feature was improved to record event data for forensic analysis and post-incident investigation.                                          |
|   7 | A new experimental rule was added to the default rule set to detect GPU hijacking attempts.                                                           |
|   8 | Plugin updates include expanded Kubernetes audit coverage for init and ephemeral containers and improved timeout handling in the container plugin.    |
|   9 | Operational improvements focus on better reload status control and corrected installation behaviors.                                                  |
|  10 | Prempt is an experimental subproject that applies Falco policies to AI coding agents to provide visibility and control over tool calls.               |
|  11 | StratoShare, a project from the Wireshark Foundation, integrates with Falco to analyze captured data and is approaching version 1.0.                  |
|  12 | The Falco Expert project provides a structured knowledge base and practical skills to help AI agents navigate and contribute to the Falco codebase.   |
|  13 | This knowledge base uses epistemic tagging to distinguish between facts and assumptions, ensuring accurate and cited answers from coding agents.      |
|  14 | Practical skills in Falco Expert include development environments, rule authoring validation, and automated pull request review capabilities.         |
|  15 | The Falco ecosystem now includes the Falco Operator for Kubernetes management and Falco Sidekick for event routing.                                   |
|  16 | Falco Operator version 0.5 introduces centralized registry authentication and a new ArtifactNode custom resource for per-node status tracking.        |
|  17 | Rules are now validated against the specific Falco version before installation to prevent corruption of runtime security configurations.              |
|  18 | Falco Sidekick version 3 was rewritten from scratch to overcome design limitations of the previous version.                                           |
|  19 | The new Sidekick features real pipeline management with independent buffers, workers, and circuit breakers for each output.                           |
|  20 | Configuration can now be managed live via API or UI without requiring service restarts or manual YAML edits.                                          |
|  21 | Sidekick v3 consolidates the API and UI into a single binary, eliminating the need for external services like Redis.                                  |
|  22 | The new UI includes a dashboard for event monitoring, a pipeline configuration wizard, and a live event viewer with filtering capabilities.           |
|  23 | Beta one of Sidekick v3 supports 24 stable outputs including chat tools, observability backends, and cloud providers.                                 |
|  24 | Falco Talon remains in the ecosystem to react to alerts by taking actions such as killing processes or modifying network policies.                    |
|  25 | The project is seeking contributors for Talon to ensure its continued maintenance and future development.                                             |
|  26 | Gvisor support was removed from the core to improve maintainability, with plans to support it via the plugin API in the future.                       |
|  27 | The community is encouraged to use Falco Expert to lower the barrier to entry for contributing to the project.                                        |

# Video

[![Video thumbnail](https://img.youtube.com/vi/p0OmSLcJMqY/hqdefault.jpg)](https://www.youtube.com/watch?v=p0OmSLcJMqY)

[Watch on YouTube](https://www.youtube.com/watch?v=p0OmSLcJMqY)
