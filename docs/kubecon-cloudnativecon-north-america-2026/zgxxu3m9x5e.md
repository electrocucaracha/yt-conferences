---
layout: default
title: "Plug and Play Volumes, hold the Pod - Piotr Prokop PL & Sreeja Varnam, NVIDIA"
nav_order: 112
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "NVIDIA engineers Peter and Trisha presented their approach to optimizing hot plug operations in the GeForce Now infrastructure, highlighting the need for fast and reliable storage attachment within..."
resource: "https://www.youtube.com/watch?v=ZgxxU3M9X5E"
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

NVIDIA engineers Peter and Trisha presented their approach to optimizing hot plug operations in the GeForce Now infrastructure, highlighting the need for fast and reliable storage attachment within running virtual machines.
They explained that the standard KubeVirt hot plug API relies on creating an attachment pod, which introduces significant latency due to Kubernetes scheduling and reconciliation loops, often taking eight to twenty seconds.
To address this, NVIDIA implemented a downstream solution where the virt-handler communicates directly with their CSI provider, bypassing the Kubernetes API and pod scheduling to reduce attachment times to under four seconds.
However, this custom implementation creates high maintenance costs and tight coupling with their specific storage provider.
Consequently, they proposed an upstream enhancement (KEP-293) that decomposes the monolithic hot plug API into distinct delivery, attach, and detach stages, introducing a new "discovery" mechanism for node-local volumes that allows providers to publish devices directly to a watched path without requiring pod creation.
This proposed design aims to provide a short delivery path for localStorage while keeping the standard KubeVirt attachment logic intact, thereby reducing maintenance overhead and improving latency for all users.

# Main Points

|   # | Main point                                                                                                                                              |
| --: | ------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | Hot plug allows attaching and detaching devices to a running system without rebooting, enabling applications in VMs to use them.                        |
|   2 | NVIDIA GeForce Now requires fast and reliable hot plug, specifically exposing volumes to VMs within seven seconds.                                      |
|   3 | The system must support attaching storage during live sessions using persistent volumes or localStorage.                                                |
|   4 | Automatic recovery and cleanup mechanisms are required when errors occur during the hot plug process.                                                   |
|   5 | KubeVirt currently uses a hot plug API that creates a new attachment pod to deliver volumes to the VM.                                                  |
|   6 | This default path involves scheduling a pod, setting up network, and reconciling loops, which adds significant latency.                                 |
|   7 | The monolithic KubeVirt API forces the use of attachment pods even for local disks already present on the node.                                         |
|   8 | NVIDIA implemented a downstream solution that bypasses Kubernetes API and pod scheduling by having virt-handler talk directly to the CSI provider.      |
|   9 | This direct path reduced volume hot plug time from 8 to 20 seconds to under 4 seconds in tests.                                                         |
|  10 | The downstream approach skips virt-controller interactions and pod scheduling to minimize latency.                                                      |
|  11 | The main drawback of the downstream solution is high maintenance costs and tight coupling to NVIDIA's specific storage provider.                        |
|  12 | Upgrading KubeVirt versions requires additional integration work and validation due to the custom code spread across multiple components.               |
|  13 | Enhancement Proposal 293 proposes decomposing the monolithic hot plug API into three interfaces: delivery, attach, and detach.                          |
|  14 | The proposal integrates storage providers outside KubeVirt, allowing them to supply volume delivery while reusing existing attach and detach workflows. |
|  15 | The design preserves existing behavior by default, adding an extension path rather than replacing the standard flow.                                    |
|  16 | Stage one, delivery, is pluggable and supports both the existing attachment pod method and a new discovery option for node-local volumes.               |
|  17 | Stage two, attach, involves KubeVirt exposing the volume to the virt-launcher, which then attaches the disk to the guest.                               |
|  18 | Stage three, detach, removes the disk from the domain via libvirt and cleans up launcher access.                                                        |
|  19 | Delivery providers can supply volumes as file-backed images or raw block devices.                                                                       |
|  20 | For file-backed volumes, KubeVirt bind mounts the file into the launcher.                                                                               |
|  21 | For raw block volumes, KubeVirt reads major and minor numbers to create device nodes and configure cgroup permissions.                                  |
|  22 | The discovery flow requires declaring a hot-pluggable volume slot in the VMI before hot plug.                                                           |
|  23 | The provider publishes the file or block device at a declared discovery path.                                                                           |
|  24 | Virt-handler watches the directory, validates the entry, and triggers the attachment to the guest.                                                      |
|  25 | Detach ordering is critical for node-local volumes, requiring guest detach to complete before backing storage is released.                              |
|  26 | Ownership is divided among the volume provider for storage lifecycle, KubeVirt for attachment and discovery, and the platform for coordination.         |
|  27 | Three delivery methods exist: default KubeVirt attachment pod, NVIDIA downstream direct CSI call, and the proposed discovery model.                     |
|  28 | The discovery model provides a short delivery path for node-local storage without duplicating VM attachment logic.                                      |
|  29 | The design is currently in review, and feedback from users with similar storage integrations is requested.                                              |

# Video

[![Video thumbnail](https://img.youtube.com/vi/ZgxxU3M9X5E/hqdefault.jpg)](https://www.youtube.com/watch?v=ZgxxU3M9X5E)

[Watch on YouTube](https://www.youtube.com/watch?v=ZgxxU3M9X5E)
