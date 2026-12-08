---
layout: default
title: "The Healthy Cluster, The Unhealthy VM:Why Infrastructure Metrics Are Only Half the Stor... Smit Jain"
nav_order: 173
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Smith Jain, a member of technical staff at Everpure, presents a case for integrating guest telemetry with infrastructure telemetry in KubeVirt environments to achieve a complete view of production ..."
resource: "https://www.youtube.com/watch?v=gIk7X1pBwZ8"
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

Smith Jain, a member of technical staff at Everpure, presents a case for integrating guest telemetry with infrastructure telemetry in KubeVirt environments to achieve a complete view of production workload health.
He argues that while infrastructure telemetry confirms the health of Kubernetes nodes, storage, and networking, it often fails to detect issues within the guest operating system, such as file system exhaustion, disk I/O errors, or specific OS-level failures like Windows Event 129.
By combining both data sources, administrators can better detect OS failures, measure the actual impact of hardware faults, narrow down the troubleshooting scope, correlate infrastructure events with application performance, and validate remediation efforts.
Jain illustrates these benefits with practical incidents, including a Linux VM failing due to a full file system despite healthy infrastructure metrics, and a noisy neighbor scenario where one VM saturated disk bandwidth, causing timeouts for others.
To facilitate this, he introduces the open-source KubeVirt Observability Operator, which automates the collection of guest metrics and logs into Prometheus and Loki, providing unified dashboards and alerting capabilities that complement existing Kubernetes metrics to enable faster and more accurate triage.

# Main Points

|   # | Main point                                                                                                                                                                           |
| --: | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
|   1 | Infrastructure telemetry confirms cluster and node health but fails to detect internal guest OS issues like IO errors or application crashes.                                        |
|   2 | Guest telemetry is equally important as infrastructure telemetry because it reveals file system health, disk IO errors, and resource utilization inside the VM.                      |
|   3 | Combining guest and infrastructure telemetry provides a complete view, enabling faster detection of OS failures that KubeVirt cannot identify on its own.                            |
|   4 | Guest telemetry helps measure the actual impact of hardware faults, such as a faulty HBA, by identifying which specific VMs are affected for prioritized action.                     |
|   5 | It narrows the troubleshooting blast radius by providing hints on whether IO is waiting for disk, CPU, or memory, reducing the scope of investigation.                               |
|   6 | Correlating guest and infrastructure data helps connect infrastructure operations, such as volume snapshots, to resulting VM workload latency spikes.                                |
|   7 | Guest telemetry validates remediation efforts by showing that previously distorted metrics have returned to normal levels after an issue is resolved.                                |
|   8 | It supports workload right-sizing by revealing whether allocated VM resources are sufficient or excessive for the actual application demands.                                        |
|   9 | In a Linux VM incident, a full 50GB file system caused application failures despite healthy infrastructure telemetry, highlighting that file system usage differs from volume usage. |
|  10 | Guest telemetry alerts could have detected the 70% file system threshold, allowing expansion before the disk filled up and applications crashed.                                     |
|  11 | In a Windows VM incident, guest telemetry enabled correlation between storage reset events and Windows Event 129 IO timeouts without logging into the VM.                            |
|  12 | In a noisy neighbor scenario, guest telemetry identified that one VM saturated disk bandwidth, causing timeouts for other VMs on the same node.                                      |
|  13 | Volume-level throttling was applied to resolve the noisy neighbor issue, and guest telemetry metrics confirmed that IO latency and CPU usage normalized.                             |
|  14 | A practical triage workflow uses combined alerts to scope affected VMs, compare dependencies, confirm root causes, and validate remediation.                                         |
|  15 | The KubeVirt Observability Operator is an open-source tool that automates the collection of guest metrics and logs within a Kubernetes cluster.                                      |
|  16 | The operator auto-onboards metrics by deploying node exporters or Windows exporters based on the OS label specified in the VM spec.                                                  |
|  17 | It configures Alloy to send event logs and syslogs to Loki, facilitating the detection of specific errors like Event 129, BSODs, or file system corruption.                          |
|  18 | Metrics are centralized in Prometheus and logs in Loki, supporting the creation of unified dashboards for both Linux and Windows environments.                                       |
|  19 | The operator complements existing Kubernetes metrics rather than replacing them, and it supports building alerting systems integrated with tools like Slack.                         |

# Video

[![Video thumbnail](https://img.youtube.com/vi/gIk7X1pBwZ8/hqdefault.jpg)](https://www.youtube.com/watch?v=gIk7X1pBwZ8)

[Watch on YouTube](https://www.youtube.com/watch?v=gIk7X1pBwZ8)
