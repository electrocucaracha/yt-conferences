---
layout: default
title: "Deep Dive Into the DRA Driver... Shiva Krishna Merla, NVIDIA & Varun Ramachandra Sekar US, Nvidia"
nav_order: 351
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Shiva and Vun from Nvidia presented the current status and upcoming features of the Nvidia DRA driver for GPUs, detailing its architecture which includes node-level plugins for GPUs and compute dom..."
resource: "https://www.youtube.com/watch?v=vYDpOV7IvEc"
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

Shiva and Vun from Nvidia presented the current status and upcoming features of the Nvidia DRA driver for GPUs, detailing its architecture which includes node-level plugins for GPUs and compute domains, as well as control-plane components like the compute domain controller.
The session covered deployment options via Helm charts or the GPU Operator, highlighting that the DRA stack uses CDI instead of the Nvidia Container Toolkit and supports various GPU sharing modes, including time slicing, MPS, and MIG, with upcoming enhancements for system-mediated sharing and virtual GPUs.
The speakers also demonstrated full integration with KubeVirt for virtualized workloads, explaining how the driver manages pass-through GPU allocation and driver switching between Nvidia and VFIO modes to support both container and VM workloads on the same node.
Additionally, they discussed improvements to compute domains for multi-node NVLink workloads, introducing a new daemon set API to pre-deploy IMX daemons for reduced latency and enabling multiple pods per node with unique channels.
Finally, the presentation addressed migration strategies from device plugins to DRA, noting that full GPU and MIG requests can be automatically translated, while time-slicing and MPS migrations are planned for future releases, and emphasized that many DRA features have reached beta status in Kubernetes 1.36.

# Main Points

|   # | Main point                                                                                                                                                                    |
| --: | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | Shiva and Vun from Nvidia presented the current status and upcoming features of the Nvidia DRA driver for GPUs.                                                               |
|   2 | The DRA stack consists of node-level GPU and compute domain plugins, a control plane compute domain controller, and core API objects like device classes and resource slices. |
|   3 | Deployment is supported via a standard Helm chart published to the Kubernetes registry or through the GPU Operator using the new GPU Cluster API.                             |
|   4 | The DRA stack uses CDI instead of the Nvidia Container Toolkit and manages components like MIG and VFIO managers within a single driver.                                      |
|   5 | GPU Operator currently does not support mixed-mode clusters with device plugins, but migration support from device plugins to DRA is planned for the next release.            |
|   6 | Key DRA APIs include device classes for filtering devices, resource slices for inventory, and resource claims for allocation.                                                 |
|   7 | The driver supports all GPU sharing modes including time slicing, MPS, and MIG partitioning, with pass-through support added in the last release.                             |
|   8 | Upcoming releases will add support for Nvidia Virtual GPUs (vGPUs) and system-mediated sharing across multiple namespaces using consumable capacity.                          |
|   9 | Health monitoring uses NVML to publish device taints in resource slices, preventing scheduling on faulty GPUs unless tolerations are applied.                                 |
|  10 | A new DRA resource health status API will propagate GPU events directly to pod status in the next release.                                                                    |
|  11 | Full integration with Kubewarden enables virtualized workloads by translating VM objects into pods and switching GPUs to VFIO drivers for pass-through.                       |
|  12 | The driver publishes both regular GPU and VFIO device types with the same PCI bus ID, ensuring mutual exclusion during allocation.                                            |
|  13 | Compute domains facilitate multi-node workloads on systems like GB200 by managing IMX daemons for fabric handle sharing.                                                      |
|  14 | Current compute domain limitations allow only one pod per node using channel zero, which will be expanded to support multiple pods with unique channels in the next release.  |
|  15 | A new compute domain daemon set API allows pre-deployment of IMX daemons to reduce latency and supports rolling updates across clusters.                                      |
|  16 | Upcoming changes enable NVLink communication between different pods on the same node without requiring host IPC or mounts.                                                    |
|  17 | Migration from device plugins to DRA is supported for full GPUs and MIGs via automatic translation of resource requests, while time-slicing and MPS migration are pending.    |
|  18 | Most DRA features have moved to beta in Kubernetes 1.36, and the driver plans to graduate all alpha features to beta in the next release.                                     |
|  19 | The daemon set works with cluster node autoscalers by labeling new nodes with cluster IDs to trigger IMX daemon deployment.                                                   |
|  20 | Future releases will support MIG-backed vGPUs following the initial addition of traditional vGPU support.                                                                     |

# Video

[![Video thumbnail](https://img.youtube.com/vi/vYDpOV7IvEc/hqdefault.jpg)](https://www.youtube.com/watch?v=vYDpOV7IvEc)

[Watch on YouTube](https://www.youtube.com/watch?v=vYDpOV7IvEc)
