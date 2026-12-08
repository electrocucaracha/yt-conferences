---
layout: default
title: "When the Clock Lies: How an 8-Minute Time Skew Locked Kubernetes... Akhil Mohan, VMware by Broadcom"
nav_order: 170
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: 'A power failure on an ESXi host caused an eight-minute clock skew in a Kubernetes cluster, locking a CSI pod in a "create container" error for 19 hours.'
resource: "https://www.youtube.com/watch?v=VapUpUGylDg"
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

A power failure on an ESXi host caused an eight-minute clock skew in a Kubernetes cluster, locking a CSI pod in a "create container" error for 19 hours.
The issue stemmed from the host’s RTC being ahead, causing the guest VM to boot with a future timestamp; consequently, service account tokens issued by the API server were rejected by other control plane nodes as "not valid yet" due to the time discrepancy.
Although the chrony service corrected the clock 45 seconds after boot, the kubelet had already started and created container attempts with future timestamps.
Because kubelet sorts container statuses by creation time and uses a 60-second leeway for token validation, it incorrectly identified the failed, future-dated attempt as the latest, preventing the successful, correctly-timed attempt from being recognized.
The recommended fix is to configure the kubelet service to wait for the chrony-wait service to complete time synchronization before starting, ensuring the system clock is accurate before any containers are created or tokens are issued.

# Main Points

|   # | Main point                                                                                                                       |
| --: | -------------------------------------------------------------------------------------------------------------------------------- |
|   1 | An eight-minute time skew caused by an ESXi host power failure locked a Kubernetes cluster for a day.                            |
|   2 | The vSphere CSI pod remained stuck in a create container error with over 5,000 retries.                                          |
|   3 | Kubelet logs showed CSI socket missing errors, while CRI-CTL indicated the node driver registrar was already running.            |
|   4 | The root cause was a container name reservation conflict where Kubelet tried to recreate a running container.                    |
|   5 | The environment consisted of a vSphere cluster with ESXi VMs, ContainerD 2.2, and Kubernetes 1.35.                               |
|   6 | Kubelet generates container attempt numbers based on the previous instance's restart count plus one.                             |
|   7 | Q-proxy logs revealed unauthorized errors because service account tokens were issued in the future.                              |
|   8 | The API server rejected tokens as not valid yet due to a clock discrepancy between control plane nodes.                          |
|   9 | Journal logs showed the system time jumped backwards 45 seconds after boot due to chrony synchronization.                        |
|  10 | The host RTC was ahead by eight minutes, which was inherited by the guest VM kernel upon reboot.                                 |
|  11 | Kubelet started three seconds after boot, before chrony completed its time synchronization at 33 seconds.                        |
|  12 | JWT tokens include a not-before timestamp, and Kubernetes uses a default leeway of one minute for validation.                    |
|  13 | The CSI pod crashed repeatedly for seven minutes until the actual time caught up with the future-dated tokens.                   |
|  14 | The pod eventually started successfully within the 60-second leeway window but remained stuck in an error state.                 |
|  15 | Kubelet sorts container statuses by created-at timestamp, causing it to identify the older, crashed attempt as the latest.       |
|  16 | The pod lifecycle event generator deleted the newer running attempt and tried to recreate it, creating a non-recoverable loop.   |
|  17 | The recommended fix is to configure the Kubelet service to wait for the chrony-wait service using the After directive.           |
|  18 | Using After ensures Kubelet starts after time sync, with a fail-open timeout to prevent nodes from never booting.                |
|  19 | Upstream Kubernetes issues regarding time drift have been unresolved for years, favoring system-level time sync solutions.       |
|  20 | Only pods starting within the specific leeway window during the time skew experienced this locking behavior.                     |
|  21 | Storage functionality remained intact on the node, but the Kubelet's incorrect view prevented the DaemonSet from becoming ready. |
|  22 | Administrators should ensure Kubelet depends on time synchronization services to avoid similar clock skew issues.                |

# Video

[![Video thumbnail](https://img.youtube.com/vi/VapUpUGylDg/hqdefault.jpg)](https://www.youtube.com/watch?v=VapUpUGylDg)

[Watch on YouTube](https://www.youtube.com/watch?v=VapUpUGylDg)
