---
layout: default
title: "Legacy-Free, Zero-Maintenance Bare Metal Kubernetes Clusters With... Felicitas Pojtinger, LiveKit"
nav_order: 151
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Felicitas, a software engineer at LifeKit, presents a comprehensive framework for building legacy-free, zero-maintenance bare metal Kubernetes clusters using RISC-V architecture and immutable Linux."
resource: "https://www.youtube.com/watch?v=l6JX3l1APWo"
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

Felicitas, a software engineer at LifeKit, presents a comprehensive framework for building legacy-free, zero-maintenance bare metal Kubernetes clusters using RISC-V architecture and immutable Linux.
The talk argues that to truly own one's computing stack, organizations must move beyond proprietary x86 and ARM ecosystems, which rely on opaque firmware blobs and restricted licenses, toward a fully open and inspectable hardware foundation.
By leveraging the RISC-V instruction set, specifically the RVA23 profile, the speaker demonstrates how to achieve full transparency from the silicon level up to the application layer, citing the Spacemi K3 as the first commercially available chip supporting this standard.
The presentation details a robust technical pipeline that includes autonomous hardware enablement via a project called "push rod," which uses mechanical solenoids and remote MCP servers to flash boards and debug systems without physical presence.
The system utilizes immutable images built with Buildroot and managed through systemd’s `systemd-update` and DDI (Distributable Disk Images) extensions, allowing for secure, signed updates and configuration overlays.
Security is enforced through a rigorous trust system that employs TPMs for remote attestation, PCR measurements, and signed system reports to verify that the hardware and software states match expected configurations.
Finally, the speaker demonstrates running a K3s Kubernetes cluster on this stack, showcasing features like checkpoint/restore migration with attested trust, thereby proving that a fully open, secure, and maintainable infrastructure is achievable from the metal to the cluster.

# Main Points

|   # | Main point                                                                                                                                                                                       |
| --: | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
|   1 | The speaker advocates for owning the entire technology stack, from silicon and firmware to the kernel and cluster, to avoid reliance on proprietary blobs and rented control planes.             |
|   2 | RISC-V is presented as a vendor-neutral, open instruction set that eliminates the licensing restrictions and binary blobs inherent in x86 and ARM architectures.                                 |
|   3 | The Spacemi K3 board is highlighted as the first commercially available RVA23 chip, featuring X100 cores for Linux and A100 cores for AI inference without a dedicated GPU.                      |
|   4 | A project called Pushrod enables autonomous hardware enablement by using solenoids to physically press power and reset buttons, allowing remote flashing and debugging via an MCP server.        |
|   5 | The system utilizes a simple boot chain consisting of a first-stage bootloader, an open-source real-time OS, OpenSBI, EDK2, and systemd-boot to launch a UKI.                                    |
|   6 | Buildroot is used to create static, immutable images locally, avoiding the complexity and mutability associated with traditional package managers like DNF or APT.                               |
|   7 | Systemd-update is employed for image management, using Distributable Disk Images (DDIs) and system extensions to overlay features like Kubernetes and Podman onto the immutable root filesystem. |
|   8 | Remote attestation is achieved using a TPM to record PCR measurements of the boot process, allowing verifiers to cryptographically confirm the system is in an expected, untampered state.       |
|   9 | The speaker demonstrates a secure fleet management workflow where updates are signed, deployed, and verified autonomously, ensuring that only trusted configurations are executed.               |
|  10 | Kubernetes is run on the RISC-V hardware via a signed K3s system extension, with the system refusing to execute unsigned or modified extensions to maintain security.                            |
|  11 | Checkpoint/restore and migration capabilities are integrated with remote attestation to ensure that live process memory is only migrated between trusted, verified nodes.                        |
|  12 | The overall goal is to create a fully open, inspectable, and secure infrastructure where hardware is as transparent as software, enabling true ownership of the compute environment.             |

# Video

[![Video thumbnail](https://img.youtube.com/vi/l6JX3l1APWo/hqdefault.jpg)](https://www.youtube.com/watch?v=l6JX3l1APWo)

[Watch on YouTube](https://www.youtube.com/watch?v=l6JX3l1APWo)
