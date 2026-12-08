---
layout: default
title: "CRI-O: Plug It, Tune It, Share It — Extending and... Sohan Kunkerkar & Ayato Tokubi, Red Hat"
nav_order: 250
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "This presentation by Red Hat engineers Sohan Kunkikar and Atto Kobi details recent developments in CRI-O, a purpose-built container runtime for Kubernetes, highlighting its integration with Podman ..."
resource: "https://www.youtube.com/watch?v=XWG91W_Nr18"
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

This presentation by Red Hat engineers Sohan Kunkikar and Atto Kobi details recent developments in CRI-O, a purpose-built container runtime for Kubernetes, highlighting its integration with Podman libraries and adherence to Kubernetes lifecycle versions.
The speakers introduce the Node Resource Interface (NRI) as a powerful pluggable mechanism for injecting custom logic into container runtimes, demonstrating its utility in adjusting resource limits, managing CPU and memory topology, and handling device interfaces, while cautioning users to prioritize standard Kubernetes APIs and restrict NRI socket access to maintain cluster stability.
A significant portion of the talk focuses on the evolution of the Memory QoS feature, explaining how it uses kernel cgroups to protect memory requests and throttle usage to prevent OOM kills, with new "soft" and "hard" reservation knobs introduced in Kubernetes 1.38 to better handle mixed workloads.
Additionally, the team outlines ongoing efforts to integrate memory pressure detection with the Vertical Pod Autoscaler (VPA) to enable in-place pod resizing, proposes enhancements to Kubelet memory efficiency through chunked streaming and delta scoping, and discusses the progress of P2P image sharing via the Spiegel registry, inviting community feedback to drive future roadmap items.

# Main Points

|   # | Main point                                                                                                                                                                                                                             |
| --: | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | CRI-O is a purpose-built container runtime for Kubernetes that receives requests from kubelet, creates OCI specs, and uses CRI-O and CRI-O-RS for monitoring.                                                                          |
|   2 | CRI-O shares image and storage libraries with Podman, allowing shared troubleshooting knowledge, and aligns its minor versions with Kubernetes minor versions.                                                                         |
|   3 | Recent CRI-O updates include 225 merged PRs, 53 unique authors, and 48 releases, with enhancements in CNI plugin health checks and confidential container support.                                                                     |
|   4 | NRI (Node Resource Interface) is a pluggable interface for adding custom logic to container runtimes like CRI-O, allowing adjustments to container settings and resource allocation.                                                   |
|   5 | NRI plugins can subscribe to lifecycle events to run custom logic or request configuration changes, such as adjusting ulimits for file servers or configuring CPU and memory topology for HPC workloads.                               |
|   6 | NRI integrates with CDI (Container Device Interface) to resolve device names to specs, separating device information from workload policy, as demonstrated by the NVIDIA NRI plugin.                                                   |
|   7 | NRI differs from OCI hooks by operating as a daemon that reacts to runtime events and manages namespace access, whereas OCI hooks execute commands at specific stages without an API to return modified specs.                         |
|   8 | Best practices for NRI usage include starting with standard Kubernetes APIs, using only trusted plugins, restricting socket access, defining setting ownership, and planning for plugin failures using the new failure policy feature. |
|   9 | Upstream enhancement proposals include bind mount options for volume security, writable cgroups for non-privileged containers, and cgroup namespaces for nested containers.                                                            |
|  10 | Additional proposals cover pod container ulimits, OCI security profiles for custom seccomp via artifacts, exec session identity for auditing, checkpoint/restore for warm starts, and network isolated pods for AI agents.             |
|  11 | Memory QoS features in Kubernetes 1.37 include protection via memory.min for guaranteed pods and throttling via memory.high for burstable pods, both of which are opt-in to prevent unexpected behavior during upgrades.               |
|  12 | The interaction between memory.high and swap is critical; without swap, containers may be throttled significantly, reducing performance from 900 to 0.5 operations per second in tested scenarios.                                     |
|  13 | Kubernetes 1.38 introduces soft and hard knobs for memory reservation policy to address cases where guaranteed pods consume idle cache, allowing both guaranteed and burstable pods to run under soft reservation.                     |
|  14 | Current memory QoS knobs are node-level, which is insufficient for mixed workloads; future work aims to enable per-pod or per-container memory QoS settings to handle diverse requirements like databases and batch jobs.              |
|  15 | To handle memory stalls, the team proposes leveraging the Vertical Pod Autoscaler (VPA) to detect pressure via PSI data and resize pods in place, treating stalls as an OOM kill to avoid long delays in resource adjustment.          |
|  16 | VPA integration allows for fast-path resizing by reading memory PSI data, detecting high memory consumption, and adjusting resources without evicting pods, improving performance during memory pressure.                              |
|  17 | Kubelet memory optimization proposals include changing the wire format to send chunks by size rather than count and implementing delta scoping to send only changed fields, aiming to reduce Kubelet memory usage.                     |
|  18 | P2P image sharing via Spiegel CRI-O faces challenges because CRI-O unpacks layers while Spiegel requires exact blobs, necessitating changes in containerd image management and storage handling.                                       |
|  19 | LocalStorage QoS, such as block IO throughput limits, is not universally supported upstream and is currently addressed through NRI plugins rather than native Kubelet features.                                                        |

# Video

[![Video thumbnail](https://img.youtube.com/vi/XWG91W_Nr18/hqdefault.jpg)](https://www.youtube.com/watch?v=XWG91W_Nr18)

[Watch on YouTube](https://www.youtube.com/watch?v=XWG91W_Nr18)
