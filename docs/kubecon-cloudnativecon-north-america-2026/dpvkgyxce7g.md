---
layout: default
title: "Topograph - Your AI Cluster's Missing Live Transit Map - Dmitry Shmulevich, NVIDIA"
nav_order: 35
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Dimitri, a software engineer at NVIDIA, presents TopoGraph, a solution designed to address the challenge of providing accurate and up-to-date topology maps to Kubernetes schedulers for distributed ..."
resource: "https://www.youtube.com/watch?v=dPVKgyxce7g"
youtube_stats:
  view_count: 0
  like_count: 4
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

Dimitri, a software engineer at NVIDIA, presents TopoGraph, a solution designed to address the challenge of providing accurate and up-to-date topology maps to Kubernetes schedulers for distributed AI workloads.
He explains that while various sources like cloud providers and on-prem fabric tools generate topology data, they use incompatible formats that schedulers cannot directly utilize.
TopoGraph resolves this by employing pluggable providers to query specific network fabrics and generate a common topology graph, which engines then translate into the specific formats required by different schedulers and systems.
The system captures hierarchical network tiers and interconnected domains to help schedulers select optimal nodes, improving performance and reducing costs.
Looking ahead, the team plans to expand support for more cloud providers and switch vendors, while also exploring device-level topology features such as GPU-to-NIC rail mapping and accelerator click membership to enhance device allocation efficiency.

# Main Points

|   # | Main point                                                                                                                                                                                        |
| --: | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | Topology aware scheduling requires an accurate and up-to-date topology map to improve performance, GPU utilization, and reduce operating costs for distributed AI jobs.                           |
|   2 | Topology data originates from diverse sources such as cloud provider APIs, Kubernetes node labels, and on-prem fabric management tools, each with unique formats and detail levels.               |
|   3 | Schedulers cannot directly consume all topology sources and require a common view of the topology that remains current as cluster conditions change.                                              |
|   4 | Different Kubernetes systems consume topology data in various formats, including node labels for schedulers, resource claims for DRay, node feature groups for NFD, and config maps for Slinky.   |
|   5 | TopoGraph solves this problem by connecting topology data producers and consumers through pluggable components called providers and engines.                                                      |
|   6 | Providers query specific cloud or network fabrics to generate a common topology graph, while engines translate that graph into formats understandable by specific schedulers.                     |
|   7 | TopoGraph monitors relevant cluster events to update the topology map when necessary, ensuring the data stays current.                                                                            |
|   8 | The separation of providers and engines allows for easy extension, where new providers automatically work with all existing engines and vice versa.                                               |
|   9 | Current TopoGraph providers support major cloud service providers, neo clouds, on-prem environments, and simulated cluster topologies based on different network layouts.                         |
|  10 | The common topology model captures hierarchical network tiers typical of data centers and interconnected domains such as Envisalink to help schedulers find optimal node sets.                    |
|  11 | Future plans include supporting additional cloud providers and switch vendors, as well as exploring topology at the device level to determine optimal node usage.                                 |
|  12 | Device-level topology supports GPU-to-NIC rail mapping, allowing TopoGraph to identify nodes that share a network rail with the best GPU-to-NIC locality.                                         |
|  13 | TopoGraph also supports multiple accelerator clicks, which are groups of devices capable of specific communication that can change membership when links or devices degrade.                      |
|  14 | Selecting devices outside the correct click can cause workloads to lose efficiency or break, making accurate topology data essential for the array driver to perform effective device allocation. |

# Video

[![Video thumbnail](https://img.youtube.com/vi/dPVKgyxce7g/hqdefault.jpg)](https://www.youtube.com/watch?v=dPVKgyxce7g)

[Watch on YouTube](https://www.youtube.com/watch?v=dPVKgyxce7g)
