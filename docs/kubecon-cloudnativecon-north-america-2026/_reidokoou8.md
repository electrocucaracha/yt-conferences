---
layout: default
title: "Your GPU Nodes Deserve Better: Flatcar Container Linux... Jan Bronicki & Sayan Chowdhury, Microsoft"
nav_order: 254
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Jan Brainski and Sai Chaudhari, Flatcar maintainers at Microsoft, presented an overview of Flatcar Linux, a CNCF incubating project designed as a container-optimized, immutable operating system."
resource: "https://www.youtube.com/watch?v=_rEiDokooU8"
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

Jan Brainski and Sai Chaudhari, Flatcar maintainers at Microsoft, presented an overview of Flatcar Linux, a CNCF incubating project designed as a container-optimized, immutable operating system.
They explained that Flatcar addresses the challenges of OS drift and manual maintenance by treating the operating system as code, where configurations are defined in YAML (Butane) and applied atomically during boot via Ignition.
The system utilizes A/B partitioning for seamless, automatic updates and rollbacks, ensuring that every machine remains bit-for-bit reproducible and free from package manager dependencies like DNF or APT.
The presenters demonstrated practical applications, including provisioning basic services, deploying Kubernetes clusters using systemd extensions (sys-ex), and managing NVIDIA GPU drivers as versioned binary blobs that update automatically with the OS.
They concluded by highlighting Flatcar’s release channels, including a 18-month LTS option, and encouraged the audience to explore the project’s open-source demos and community resources.

# Main Points

|   # | Main point                                                                                                                                                          |
| --: | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | Flatcar Linux is a CNCF incubating project that is fully open source, primarily licensed under Apache 2.0, and owned by the community.                              |
|   2 | The project is based on CoreOS and Gentoo, utilizing components like systemd, Dracut, and GRUB, and aims to run on major clouds and bare metal.                     |
|   3 | Flatcar solves the problem of OS drift in traditional systems by treating the operating system as code, similar to how applications and infrastructure are managed. |
|   4 | The OS is immutable and image-based, meaning it is provisioned rather than installed, ensuring every machine is bit-for-bit reproducible.                           |
|   5 | Configuration is managed via Butane YAML files that are transpiled into Ignition JSON, which is applied only during the first boot to set up the system.            |
|   6 | The system does not include a package manager like DNF or YUM; instead, the entire OS is updated atomically as a single unit to prevent partial updates.            |
|   7 | Updates use A/B partitioning with USRA and USRB partitions, allowing for staged updates and automatic rollback if a new version fails to boot correctly.            |
|   8 | Release channels include Alpha, Beta, and Stable, with a stable cadence of three to four months and an 18-month Long Term Support cycle for stability.              |
|   9 | System extensions (sys-ex) allow for the installation of add-ons like Kubernetes runtimes and NVIDIA drivers, which are symlinked into the writable /usr partition. |
|  10 | GPU drivers are packaged as sys-ex blobs pinned to specific kernel versions, enabling seamless updates and rollbacks alongside the OS.                              |
|  11 | Demos showcased provisioning a VM with QEMU, running Kubernetes clusters, and updating NVIDIA drivers in-place via sys-ex configuration changes.                    |
|  12 | The project encourages users to visit flatcar.org, join the Discord community, or find the maintainers at the Project Pavilion during the conference.               |

# Video

[![Video thumbnail](https://img.youtube.com/vi/_rEiDokooU8/hqdefault.jpg)](https://www.youtube.com/watch?v=_rEiDokooU8)

[Watch on YouTube](https://www.youtube.com/watch?v=_rEiDokooU8)
