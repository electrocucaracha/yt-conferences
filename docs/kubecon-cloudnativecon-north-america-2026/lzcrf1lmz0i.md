---
layout: default
title: "ORAS Go v3: Batteries-Included Registry SDK - Terry Howe, NVIDIA"
nav_order: 311
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: 'Terry Howe, a maintainer of ORAS and Helm, introduces ORAS Go V3 as a "batteries included" registry SDK that simplifies configuration management compared to the previous version.'
resource: "https://www.youtube.com/watch?v=lzcrf1lmz0I"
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

Terry Howe, a maintainer of ORAS and Helm, introduces ORAS Go V3 as a "batteries included" registry SDK that simplifies configuration management compared to the previous version.
Unlike V2, which required manual wiring for TLS and mirroring, V3 automatically loads standard container configuration files such as Docker config JSON, auth JSON, and registries.d, mirroring the behavior of tools like Podman and Buildah.
The new version introduces a builder object that bridges registry properties and client creation, enabling advanced features like mirror support for air-gapped environments, policy-based access control, and a prioritized token flow that favors OAuth 2.0 over the distribution token flow.
Additionally, ORAS Go V3 supports namespace credentials via auth JSON, allowing for more granular access in systems like Harbor, and includes significant performance improvements such as the ability to stream large data directly without writing to disk.
To facilitate adoption, the project has migrated its module path to GitHub, welcomed 70 new contributors since branching from V2, and provided a migration guide and blog entry to help users transition to the new version.

# Main Points

|   # | Main point                                                                                                                                                                                                  |
| --: | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | Terry Howe, an ORAS and Helm maintainer, presents ORAS Go V3 as a batteries-included registry SDK that Helm will soon utilize for registry access.                                                          |
|   2 | ORAS Go V3 eliminates the need for manual TLS and mirroring configuration by providing the same configuration support found in tools like Podman and Buildah.                                               |
|   3 | A new convenience function called load configs automatically loads all associated configuration files, including Docker config JSON, auth JSON, registries comp policy JSON, and registries .d directories. |
|   4 | The configuration loading priority follows the same model as Podman, supporting signature verification via registries .d and per-registry CA certificates via certs .d.                                     |
|   5 | Migration from V2 involves using the load configs function to construct a properties object, which is an agnostic struct containing all settings associated with a specific registry or repository.         |
|   6 | The credential store in V3 loads Docker config JSON by default and uses auth JSON as a fallback, with options to configure different loading behaviors.                                                     |
|   7 | A new builder object bridges the gap between properties and client creation, allowing users to manually construct properties or derive them from any source before building a repository object.            |
|   8 | The workflow for operations like Oras copy remains similar to V2, but users gain automatic support for mirroring, which is useful for air-gapped environments or performance optimization.                  |
|   9 | Policy support allows users to deny or allow access to particular registries, enhancing security and control over registry interactions.                                                                    |
|  10 | The token flow has been updated to prioritize OAuth 2.0 if supported by the registry, falling back to the distribution token flow if necessary.                                                             |
|  11 | Support for namespace credentials is enabled through auth JSON, allowing for distinct credentials per project in registries like Harbor, which facilitates copying between Harbor instances.                |
|  12 | Performance improvements have been implemented, and a new streaming capability allows data to be moved directly without writing to disk, enabling the transfer of large data sets.                          |
|  13 | The module path has changed from OS LAN to GitHub to avoid outages, ensuring greater availability and stability for the project.                                                                            |
|  14 | The project has gained 70 new contributors since branching from V2, reflecting strong community support and engagement.                                                                                     |
|  15 | Users can get started with ORAS Go V3 by using the go get command, with a migration guide and blog entry available in the repository for guidance.                                                          |
|  16 | The team is available on Slack and will be present at the Project Pavilion the following afternoon for further interaction.                                                                                 |

# Video

[![Video thumbnail](https://img.youtube.com/vi/lzcrf1lmz0I/hqdefault.jpg)](https://www.youtube.com/watch?v=lzcrf1lmz0I)

[Watch on YouTube](https://www.youtube.com/watch?v=lzcrf1lmz0I)
