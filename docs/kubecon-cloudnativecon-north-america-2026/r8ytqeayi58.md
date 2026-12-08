---
layout: default
title: "Harbor Project - The Maintainers Session - Orlin Vasilev, Vadim Bauer & Rani Chowdary Mandepudi"
nav_order: 133
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "The Harbor maintainers track at KubeCon highlighted the release of Harbor 2.16, which introduces custom project roles, configurable proxy caching with regular expression filters, and the replacemen..."
resource: "https://www.youtube.com/watch?v=r8ytqEaYi58"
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

The Harbor maintainers track at KubeCon highlighted the release of Harbor 2.16, which introduces custom project roles, configurable proxy caching with regular expression filters, and the replacement of Redis with Valkey.
Ronnie from Arm detailed the successful integration of multi-architecture support, enabling both x86 and ARM64 builds through a unified upstream release model that includes native CI validation, updated build tooling, and multi-platform OCI manifests.
The session also addressed community health, noting a significant increase in pull requests driven by AI-assisted contributions, while urging contributors to keep changes small and link them to existing issues to facilitate efficient review.
Looking ahead to Harbor 2.17, the team outlined plans for AI model synchronization from Hugging Face, extended regular expression support for replication policies, and an upgraded scanner specification that allows for multiple concurrent vulnerability scanners and selective scanning capabilities.

# Main Points

|   # | Main point                                                                                                                                                                   |
| --: | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | Harbor 2.16 introduces custom project roles, allowing users to define roles beyond the fixed built-in set, such as a read-only admin.                                        |
|   2 | The release includes a configurable proxy cache with bandwidth limits, retention periods, and regular expression filters to control which upstream images are proxied.       |
|   3 | Under the hood, Harbor 2.16 replaces Redis with Valkey and upgrades to Postgres 18.                                                                                          |
|   4 | The update addresses numerous CVEs and security vulnerabilities, many of which were identified with the help of AI tools.                                                    |
|   5 | Arm collaboration has enabled native ARM64 support in Harbor 2.16, integrating it into the standard upstream release lifecycle.                                              |
|   6 | Multi-architecture support was achieved by extending CI workflows to ARM64, updating build tooling, and packaging both online and offline installers for both architectures. |
|   7 | OCI publishing now combines AMD64 and ARM64 images into a single multi-platform manifest.                                                                                    |
|   8 | Engineering challenges included fixing Photon OS base images to support multi-architecture and resolving race conditions in publishing processes.                            |
|   9 | Future Arm work focuses on continuous CI validation, performance tuning for ARM-based instances like AWS Graviton, and addressing upstream compatibility gaps.               |
|  10 | Harbor community statistics show 1,131 organizations engaged in the last year, with over 2,000 new GitHub stars and 400 new forks since the previous KubeCon.                |
|  11 | The number of pull requests has nearly doubled in the recent period, partly due to AI-assisted contributions, increasing the review burden on maintainers.                   |
|  12 | Contributors are advised to link PRs to existing issues, keep changes small, and be patient with review times to help manage the high volume of submissions.                 |
|  13 | Two new maintainers, Prasand and Chan Chanyu, have been added to the Harbor team.                                                                                            |
|  14 | Harbor 2.17 plans include a model sync capability to replicate AI models from Hugging Face into Harbor as OCI images using the Model Spec format.                            |
|  15 | Regular expression support will be extended to replication policies and other features that previously only supported double-star notation.                                  |
|  16 | A proposal is underway to upgrade the scanner spec to support multiple scanners simultaneously and aggregate results from various tools like linters and malware scanners.   |
|  17 | Selective scan-all functionality is being developed to allow users to define policies for rescanning specific images rather than all images.                                 |
|  18 | The Harbor 2.17 release is estimated for the spring, and the community invites feedback and contributions on the open proposals.                                             |

# Video

[![Video thumbnail](https://img.youtube.com/vi/r8ytqEaYi58/hqdefault.jpg)](https://www.youtube.com/watch?v=r8ytqEaYi58)

[Watch on YouTube](https://www.youtube.com/watch?v=r8ytqEaYi58)
