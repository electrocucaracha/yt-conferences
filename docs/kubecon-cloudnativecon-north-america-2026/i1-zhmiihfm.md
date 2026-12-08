---
layout: default
title: "Production AI on Kubernetes: Built to Scale with Oracle Cloud - Lorenzo Biava & Jeff Hoffman"
nav_order: 373
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Lorenzo from LiveKit presents a critical real-time AI service designed to handle high-stakes scenarios, such as coordinating emergency response during a major earthquake, where over 100,000 simulta..."
resource: "https://www.youtube.com/watch?v=I1-ZhmIIhFM"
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

Lorenzo from LiveKit presents a critical real-time AI service designed to handle high-stakes scenarios, such as coordinating emergency response during a major earthquake, where over 100,000 simultaneous sessions require zero dropped calls and sub-second latency.
To achieve this reliability, LiveKit leverages a global platform backed by 50,000 cores across 30-plus Kubernetes clusters, primarily hosted on Oracle Cloud, which facilitates the transfer of 120 petabytes of data.
The system is engineered for resilience through optimized agent cold boots, site isolation to prevent cascading outages, and real-time network overlays that route around intermittent failures, ensuring that calls migrate seamlessly if a server dies.
Jeff from Oracle Cloud explains how their infrastructure supports these demands by offering managed Kubernetes (OKE) across 50-plus regions, flat-rate networking with custom IP ranges, and diverse compute options including bare metal and GPUs.
This collaboration demonstrates how robust cloud infrastructure enables scalable, low-latency AI services that can withstand extreme load and network instability.

# Main Points

|   # | Main point                                                                                                                                                               |
| --: | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
|   1 | The presentation focuses on running a critical real-time AI service at scale in production, specifically for emergency response scenarios like earthquakes.              |
|   2 | In a disaster scenario, AI agents handle over 100,000 simultaneous sessions to manage calls, track missing persons, monitor gas leaks, and coordinate drones and robots. |
|   3 | The system must operate reliably during infrastructure failures, such as data center power losses and intermittent network outages, without dropping any active calls.   |
|   4 | LiveKit enables real-time interactions with a latency target of half a second for agents to hear, see, and respond to users.                                             |
|   5 | Over one million developers use LiveKit's open-source framework for building agents and robotic applications.                                                            |
|   6 | LiveKit hosts production agents on a global platform backed by 50,000 cores across more than 30 Kubernetes clusters.                                                     |
|   7 | The infrastructure transfers 120 petabytes of data, a volume comparable to two-thirds of the distance to the moon if stacked on floppy disks.                            |
|   8 | The architecture is built on Kubernetes to ensure portability, allowing users to host the stack themselves while leveraging open-source and commercial components.       |
|   9 | Agent cold boot times are optimized and pre-warmed to ensure agents are ready immediately when calls arrive.                                                             |
|  10 | The system uses a site design where data centers share no state, allowing traffic to be rerouted if one location goes dark.                                              |
|  11 | A real-time network overlay routes traffic around bad links instead of waiting for network repairs.                                                                      |
|  12 | If a server fails mid-call, the session migrates to another server before the user notices the disruption.                                                               |
|  13 | LiveKit is actively working on live agent migration in collaboration with Lupe Labs.                                                                                     |
|  14 | The underlying cloud infrastructure requires reach to multiple data centers close to users, affordable networking, and job-specific compute resources.                   |
|  15 | Oracle Cloud Infrastructure (OCI) supports this workload with OKE running in over 50 public regions across 28 countries.                                                 |
|  16 | OCI provides a consistent cluster specification across regions to facilitate failover and portability.                                                                   |
|  17 | Networking features include a flat pricing model and the ability to bring own IP ranges, supporting edges in 20 regions.                                                 |
|  18 | Compute options include various shapes tailored to specific jobs, bare metal for headroom, and GPUs available near media workloads.                                      |
|  19 | Managed Kubernetes on OCI is designed to be standard for portability while remaining open for custom node images.                                                        |
|  20 | These infrastructure requirements are not unique to real-time AI but apply to any service where the network is the critical path and demand outpaces provisioning.       |

# Video

[![Video thumbnail](https://img.youtube.com/vi/I1-ZhmIIhFM/hqdefault.jpg)](https://www.youtube.com/watch?v=I1-ZhmIIhFM)

[Watch on YouTube](https://www.youtube.com/watch?v=I1-ZhmIIhFM)
