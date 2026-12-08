---
layout: default
title: "Lima as the Universal AI Sandbox - Akihiro Suda, NTT"
nav_order: 259
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Ateshiro Suda from NTT introduces Lima, a universal AI sandbox designed to mitigate the security risks associated with untrustworthy AI agents, such as accidental file deletion, malicious package i..."
resource: "https://www.youtube.com/watch?v=SKwn_3OqCvM"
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

Ateshiro Suda from NTT introduces Lima, a universal AI sandbox designed to mitigate the security risks associated with untrustworthy AI agents, such as accidental file deletion, malicious package installation, and prompt injection attacks.
By leveraging virtual machines, Lima ensures that any potential damage remains contained within the VM or limited to specific mounted files, offering stronger isolation than traditional sandboxing technologies like Landlock or sandbox-exec.
The project supports multiple host and guest operating systems, including Linux, macOS, Windows, and FreeBSD, and integrates with various container engines like Docker and Containerd.
Suda highlights recent updates, such as the `--sync` feature which allows users to review and approve file changes before they are written back to the host, and new capabilities for GPU acceleration and real IP networking.
With over 22,000 GitHub stars and adoption by major projects like Rancher Desktop and AWS Finch, Lima is positioned as a robust, open-source solution for safely running AI agents and containers, with future plans to support multi-VM composition and CNCF graduation.

# Main Points

|   # | Main point                                                                                                                                        |
| --: | ------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | AI agents pose security risks such as accidental file deletion, malicious package installation via hallucination, and prompt injection attacks.   |
|   2 | Lima is a universal AI sandbox that isolates potential damage within a virtual machine or specified mounted files.                                |
|   3 | Lima supports running Linux, macOS, FreeBSD, and Windows guest operating systems on Linux, macOS, and Windows hosts.                              |
|   4 | The project supports multiple container engines including Containerd, Docker, Podman, and CRI-O.                                                  |
|   5 | Lima provides automatic host file system sharing and port forwarding, which can be disabled for enhanced security.                                |
|   6 | Installation on macOS is available via Homebrew, with Containerd and nerdctl pre-installed in the default instance.                               |
|   7 | Lima differs from WSL2, Apple Container, Vagrant, and Docker Desktop by being open source and supporting multiple host and guest OS combinations. |
|   8 | The project started five years ago, joined the CNCF Sandbox in 2022, and became a CNCF Incubating project last year.                              |
|   9 | Lima has over 22,000 GitHub stars and more than 240 contributors.                                                                                 |
|  10 | Third-party projects built on Lima include Colima, Rancher Desktop, AWS Finch, and various GUIs.                                                  |
|  11 | Recent adoptions include AI agent sandboxes like Rock Mux, Open CoWork, Trail of Bits Kube, and Dev VM HQ.                                        |
|  12 | Lima is used in GitHub Actions for testing compatibility and simulating multi-node Kubernetes clusters.                                           |
|  13 | Two sandboxing options exist: running the AI agent inside the VM or outside the VM connected via MCP server.                                      |
|  14 | The sync mode allows reviewing file changes before writing them back to the host, preventing accidental deletions.                                |
|  15 | Lima supports GPU acceleration for LLM inference inside the VM, translating to Apple Metal on macOS hosts.                                        |
|  16 | Version 2.0 introduced a plugin infrastructure for VM drivers and command lines.                                                                  |
|  17 | Version 2.1 added the sync feature and support for macOS and FreeBSD guests.                                                                      |
|  18 | Version 2.2 added Windows guest support, TPM emulation, and passwordless sudo opt-out for Linux guests.                                           |
|  19 | Version 2.3 introduced the HCS driver for Windows, real IP networking on Linux, USB disk attachment on macOS, and a menu-based UI.                |
|  20 | Version 2.3 also supports hiding secrets from agents and blocking connections to the host loopback.                                               |
|  21 | Future plans include extending the HCS driver, supporting GPU on Linux and Windows hosts, and implementing Lima Compose for multiple VMs.         |
|  22 | The project welcomes contributions, including AI-assisted pull requests, provided they are reviewed and tested by humans.                         |
|  23 | Lima templates are distinct from Vagrant files, though AI can assist in translating Vagrant configurations to Lima YAML.                          |
|  24 | Past vulnerabilities related to host mounts have been documented in the GitHub repository.                                                        |

# Video

[![Video thumbnail](https://img.youtube.com/vi/SKwn_3OqCvM/hqdefault.jpg)](https://www.youtube.com/watch?v=SKwn_3OqCvM)

[Watch on YouTube](https://www.youtube.com/watch?v=SKwn_3OqCvM)
