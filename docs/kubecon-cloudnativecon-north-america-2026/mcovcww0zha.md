---
layout: default
title: "Breaking up Is Hard, but the Future Is with Helm 4 - Matt Farina, SUSE & Joe Julian, Omniva"
nav_order: 258
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Helm maintainers Matt and Joe Julian emphasize the urgent need for users to migrate from Helm 3 to Helm 4, as security updates for Helm 3 end on February 10th amidst a rising trend in CVE disclosures."
resource: "https://www.youtube.com/watch?v=mcoVCwW0zhA"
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

Helm maintainers Matt and Joe Julian emphasize the urgent need for users to migrate from Helm 3 to Helm 4, as security updates for Helm 3 end on February 10th amidst a rising trend in CVE disclosures.
While Helm 4 introduces significant enhancements such as WebAssembly-based plugins for improved security and portability, richer status monitoring via K status, and server-side apply as the default for new installations, it maintains strong backward compatibility to ensure existing Helm 3 releases and charts continue to function without disruption.
The presenters highlight that Helm 4’s new SDK allows for breaking changes that enable new features, while the core package manager remains the reliable, "boring" foundation for Kubernetes deployment.
To facilitate a smooth transition, they recommend testing representative charts, updating CI/CD pipelines, verifying registry logins, and adjusting any custom plugins or post-renderers before rolling out the new binary.
The session concludes with an invitation for the community to contribute to Helm’s development, noting that AI-assisted contributions are welcome and that the project remains committed to providing a stable, mature platform for managing Kubernetes resources.

# Main Points

|   # | Main point                                                                                                                                                                        |
| --: | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | Helm 3 is approaching end of life, with security updates ending on February 10th, necessitating a migration to Helm 4.                                                            |
|   2 | Approximately 16% of provenance file downloads and 25% of actively maintained tools using the Helm SDK still rely on Helm 3.                                                      |
|   3 | The rising volume of CVE disclosures makes delaying the migration from Helm 3 increasingly risky for security.                                                                    |
|   4 | Helm 4 maintains full backward compatibility for Charts V2 and existing Helm 3 releases to prevent breaking production environments.                                              |
|   5 | WebAssembly (Wasm) plugins are introduced in Helm 4, offering sandboxing, portability across architectures, and enhanced security.                                                |
|   6 | The post-renderer functionality has transitioned from a script-based approach to a plugin-based system in Helm 4.                                                                 |
|   7 | Helm 4 defaults to server-side apply for new installations, which is more intelligent for CRDs, while retaining client-side apply for existing Helm 3 releases unless overridden. |
|   8 | Integration with K status provides richer and more standardized health check information for various Kubernetes resources.                                                        |
|   9 | Chart pinning via digests is now supported, allowing for immutable references similar to container images and enabling content-based caching.                                     |
|  10 | Multi-document values files are supported in Helm 4, allowing for better organization of configuration settings.                                                                  |
|  11 | CLI flags have been renamed for clarity, such as changing 'atomic' to 'rollback-on-failure' and 'force' to 'force-replace', though old names still work with warnings.            |
|  12 | The Helm SDK has undergone breaking changes to remove accumulated technical debt and enable new features, requiring updates for library users.                                    |
|  13 | Migration to Helm 4 involves testing representative charts, updating CI/CD pipelines, and verifying registry logins and OCI installs.                                             |
|  14 | Users are encouraged to make their first upgrade boring by testing standard commands like list, lint, and template before production rollout.                                     |
|  15 | The Helm project welcomes AI-assisted contributions to lower the barrier for developers to fix pain points and improve the tool.                                                  |
|  16 | Server-side apply provides field ownership tracking, preventing Helm from overwriting values managed by other controllers like HPAs.                                              |
|  17 | Helm 4 is a self-sufficient binary that does not require external system dependencies for core operations.                                                                        |
|  18 | The community is working to standardize health checks across the Kubernetes ecosystem to improve automatic status synchronization in Helm.                                        |

# Video

[![Video thumbnail](https://img.youtube.com/vi/mcoVCwW0zhA/hqdefault.jpg)](https://www.youtube.com/watch?v=mcoVCwW0zhA)

[Watch on YouTube](https://www.youtube.com/watch?v=mcoVCwW0zhA)
