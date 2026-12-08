---
layout: default
title: "No Network? No Problem: How We Designed for Kubernetes Nodes... Shachar Tal, Palo Alto Networks"
nav_order: 231
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: 'Shahar Tal from Palo Alto Networks presents a security-focused solution that performs "side scanning" on cloud block storage to extract sensitive data, detect vulnerabilities, and analyze AI compon...'
resource: "https://www.youtube.com/watch?v=vnYfzOENEDQ"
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

Shahar Tal from Palo Alto Networks presents a security-focused solution that performs "side scanning" on cloud block storage to extract sensitive data, detect vulnerabilities, and analyze AI components without deploying agents in production environments.
To address the challenge of operating within strictly air-gapped customer accounts that prohibit network egress, the team developed a custom communication layer that leverages cloud object storage buckets as a bidirectional messaging relay between isolated scanner nodes and the central control plane.
This system adapts concepts from Kubernetes connectivity by using agents and servers to tunnel API server and Kubelet traffic through bucket objects, enabling full interactivity for operations like pod execution and log streaming despite the lack of direct network reachability.
The architecture utilizes CSI plugins to simplify disk lifecycle management and volume attachment, while an orchestration system optimizes costs by dynamically adjusting polling frequencies and co-scheduling scan jobs to minimize resource waste.
Ultimately, this approach allows for secure, isolated scanning with minimal overhead, costing approximately 4% of the underlying compute resources, and demonstrates a viable method for managing fully air-gapped Kubernetes workloads in multi-cloud environments.

# Main Points

|   # | Main point                                                                                                                                                                                                         |
| --: | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
|   1 | Shahar Tal, a software engineer at Palo Alto Networks, presented a security-focused product that extracts information from production environments without deploying agents.                                       |
|   2 | The product performs side scanning by taking snapshots of VM disks or Kubernetes persistent volumes and materializing them into a dedicated customer-owned cloud account called an outpost.                        |
|   3 | Outposts provide administrative isolation and tightly focused permissions, ensuring scanning operations occur within the customer's environment to address threat models regarding sensitive data.                 |
|   4 | The outpost design prevents data exfiltration by restricting all ingress and egress traffic except for one specific, tightly controlled bucket used for communication.                                             |
|   5 | Scanner VMs are scheduled within the outpost, using cloud-init scripts to download configurations and perform file system archaeology, including walking file systems and interrogating OS package managers.       |
|   6 | Findings are captured in local files and uploaded to the bucket for processing by the SaaS side, which uses an IAM role to read and write to specific paths.                                                       |
|   7 | Challenges of using short-lived VMs include managing disk lifecycle orchestration, volume attachment, re-encryption flows, and gang scheduling to optimize costs and avoid straggler disks.                        |
|   8 | The lack of network reachability in outposts prevents direct observability, necessitating a custom solution for control plane and node communication in an air-gapped environment.                                 |
|   9 | The solution adapts the Kubernetes Connectivity concept, using a bucket as a rendezvous point for bidirectional messaging between the control plane and nodes.                                                     |
|  10 | An agent deployed next to Kubelet establishes a gRPC connection to a server next to the API server, relaying messages through the bucket as objects.                                                               |
|  11 | Kubelet is configured with a localhost URL for the API server, which the agent terminates locally, allowing reverse tunneling for flows initiated by Kubelet.                                                      |
|  12 | The bucket object layout includes directories for forward and reverse messaging, with files named by stream ID and sequence number to handle out-of-order messages.                                                |
|  13 | The agent uploads registration and heartbeat files, lists the bucket for new messages, and handles local connections, while the server consumes registration, monitors heartbeats, and relays API server requests. |
|  14 | A live demonstration showed kubectl commands working in an air-gapped environment, with each keystroke and log output represented by file uploads and downloads to the bucket.                                     |
|  15 | The SaaS architecture runs a cluster control plane as pods on a standard cloud-managed Kubernetes cluster to serve nodes in multiple regional outposts.                                                            |
|  16 | CSI plugins were adopted to handle file system management, mounting, and snapshot materialization, eliminating 80% of custom application code and simplifying pod scheduling.                                      |
|  17 | Costs are dominated by bucket listing operations, with polling intervals dynamically adjusted from 10 seconds to 500 milliseconds based on session activity to balance interactivity and expense.                  |
|  18 | The estimated cost of this communication mechanism is approximately $5 per VM instance per month, representing about 4% of the total compute resource cost.                                                        |
|  19 | A chicken-and-egg problem regarding bucket discovery is solved by the orchestration system tracking VM scheduling regions and feeding this signal to the proxy.                                                    |
|  20 | The team uses Carpenter for scheduling VMs based on unschedulable pods and is contributing to upstream support for cloud providers with weaker integration.                                                        |
|  21 | Future enhancements include network isolation for pods to ensure they cannot communicate with each other, aligning with the strict security requirements of the air-gapped environment.                            |

# Video

[![Video thumbnail](https://img.youtube.com/vi/vnYfzOENEDQ/hqdefault.jpg)](https://www.youtube.com/watch?v=vnYfzOENEDQ)

[Watch on YouTube](https://www.youtube.com/watch?v=vnYfzOENEDQ)
