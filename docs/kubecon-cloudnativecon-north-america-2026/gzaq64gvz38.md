---
layout: default
title: "Monitoring Power at Planet Scale with Kepler - Niki Manoledaki, Grafana Labs"
nav_order: 283
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Nikki, a staff software engineer at Grafana Labs and project leader of Kepler, presented on monitoring power in Kubernetes at KubeCon Europe, highlighting that power is a critical limiting factor f..."
resource: "https://www.youtube.com/watch?v=gzAQ64GVZ38"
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

Nikki, a staff software engineer at Grafana Labs and project leader of Kepler, presented on monitoring power in Kubernetes at KubeCon Europe, highlighting that power is a critical limiting factor for scaling compute, especially in AI, with data center consumption projected to double by 2030.
Kepler functions by reading hardware power meters from various vendors, attributing energy usage from kernel processes to containers and clusters, and exporting metrics via Prometheus or the upcoming OpenTelemetry integration.
The project has recently removed eBPF to reduce privilege requirements and improve accuracy, while adding GPU power telemetry and focusing on end user needs.
Notable users include CERN, which uses Kepler to optimize energy consumption for machine learning workloads, Project Silva for benchmarking cloud-native network functions, and Fermilab’s DUNE experiment, which utilizes the tool for scientific compute.
The speaker encouraged the community to explore Kepler for carbon accounting, edge computing, and personal home labs to better understand power costs and sustainability.

# Main Points

|   # | Main point                                                                                                                                                          |
| --: | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | Power is a limiting factor for scaling compute, especially for AI, with data center power consumption projected to double between 2024 and 2030.                    |
|   2 | Kepler reads power meters from hardware sensors such as Intel RAPL, NVIDIA NVML, and Redfish, while working on IPMI and vendor-neutral interfaces.                  |
|   3 | The tool attributes energy usage from kernel processes to containers, pods, namespaces, and clusters using a specific attribution model.                            |
|   4 | Kepler currently functions as a Prometheus exporter and is developing OpenTelemetry integration for metric export.                                                  |
|   5 | Recent feature updates include removing eBPF to reduce privileges and improve accuracy, training models for public clouds, and adding GPU power telemetry.          |
|   6 | CERN has used Kepler for over a year to monitor energy consumption of servers for machine learning tasks related to the Large Hadron Collider.                      |
|   7 | CERN utilized Kepler to identify cost and power-efficient workload placements across their heterogeneous GPU fleet.                                                 |
|   8 | Project Silva, a Linux Foundation Europe project involving major telcos, uses Kepler to benchmark cloud-native network functions before production deployment.      |
|   9 | Fermilab deployed Kepler in ProtoDUNE at CERN and for the DUNE experiment, which investigates matter-antimatter asymmetry using servers located a mile underground. |
|  10 | Two independent sites at CERN adopted Kepler without initially knowing about each other's usage.                                                                    |
|  11 | Kepler supports various use cases including carbon accounting in Europe and edge computing.                                                                         |
|  12 | Users are encouraged to test Kepler in home labs to analyze GPU costs and power bills.                                                                              |
|  13 | The Kepler project is part of the Technical Community Group for Environmental Sustainability and has a dedicated Slack channel for community engagement.            |

# Video

[![Video thumbnail](https://img.youtube.com/vi/gzAQ64GVZ38/hqdefault.jpg)](https://www.youtube.com/watch?v=gzAQ64GVZ38)

[Watch on YouTube](https://www.youtube.com/watch?v=gzAQ64GVZ38)
