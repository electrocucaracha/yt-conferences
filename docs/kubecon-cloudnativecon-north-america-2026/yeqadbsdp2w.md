---
layout: default
title: "Extending the Immutable OS: Adding Tools to Flatcar with Systemd-Sysext - Jan Bronicki, Microsoft"
nav_order: 282
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Jan Bronicki, a maintainer of Flatcar Container Linux and software engineer at Microsoft, presents an overview of Flatcar as an immutable, declarative, and container-optimized operating system."
resource: "https://www.youtube.com/watch?v=YeQADbSDP2w"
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

Jan Bronicki, a maintainer of Flatcar Container Linux and software engineer at Microsoft, presents an overview of Flatcar as an immutable, declarative, and container-optimized operating system.
He explains that while the core system, particularly the /usr directory, is immutable and verifiable to prevent tampering, users still require specific runtime tools such as GPU drivers or Kubernetes binaries.
To address this without compromising security, Flatcar utilizes systemd sysext, which creates a signed, verifiable overlay on top of the immutable base to integrate necessary software.
This process is managed declaratively through Butane, a YAML-based configuration tool that allows users to define required extensions, which are then automatically linked and loaded at boot.
Bronicki emphasizes that this approach maintains the system’s integrity and verifiability while providing the flexibility needed for workloads, and he invites the community to engage with the open-source project via their Discord channel or upcoming kiosk sessions.

# Main Points

|   # | Main point                                                                                                                   |
| --: | ---------------------------------------------------------------------------------------------------------------------------- |
|   1 | Jan Bronicki is a maintainer of Flatcar Container Linux and a software engineer at Microsoft.                                |
|   2 | Flatcar Linux is an immutable, declarative, container-optimized operating system designed for running workloads.             |
|   3 | The core of the operating system, specifically the /usr directory, is immutable and verifiable to protect against tampering. |
|   4 | Traditional package managers like apt, dnf, or Portage are not available on Flatcar systems.                                 |
|   5 | Systemd sysext is used to add necessary runtime tooling to the immutable system.                                             |
|   6 | Sysext creates an overlay on top of /usr to add specific runtimes, GPU drivers, or other required binaries.                  |
|   7 | The system links these added components to the user space while maintaining the immutable base.                              |
|   8 | Sysext extensions are signed, verifiable blobs that integrate with the system's verification mechanisms.                     |
|   9 | This approach prevents undetected tampering with added software components.                                                  |
|  10 | Butane is the declarative configuration tool for Flatcar, using YAML to define the operating system as code.                 |
|  11 | Users can declare specific software versions and sources in Butane configurations.                                           |
|  12 | Offline sources can be used for software installation via Butane.                                                            |
|  13 | At boot, the system recognizes the configuration and links the specified binaries to /usr.                                   |
|  14 | Users can create their own sysext extensions or request the Flatcar team to create them.                                     |
|  15 | The project aims to provide flexibility for user-controlled software while preserving system immutability.                   |
|  16 | Flatcar is an open, community-driven project.                                                                                |
|  17 | The team invites users to join their booth at P8A on Tuesday, Wednesday, or Thursday.                                        |
|  18 | A Discord channel is available for communication with the Flatcar team.                                                      |

# Video

[![Video thumbnail](https://img.youtube.com/vi/YeQADbSDP2w/hqdefault.jpg)](https://www.youtube.com/watch?v=YeQADbSDP2w)

[Watch on YouTube](https://www.youtube.com/watch?v=YeQADbSDP2w)
