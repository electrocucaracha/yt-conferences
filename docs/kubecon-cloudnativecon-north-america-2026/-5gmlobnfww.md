---
layout: default
title: "From Zero to GPU Cloud: 12 months building Mistral Compute on top of... Léonard Suslian, Mistral AI"
nav_order: 121
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Leo, a software engineer at Mistral AI, presented a detailed overview of Mistral Compute, a bare-metal Kubernetes-as-a-Service platform built to manage 5,000 GPU hosts across European data centers."
resource: "https://www.youtube.com/watch?v=-5gmLoBnfWw"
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

Leo, a software engineer at Mistral AI, presented a detailed overview of Mistral Compute, a bare-metal Kubernetes-as-a-Service platform built to manage 5,000 GPU hosts across European data centers.
The system utilizes a stack of open-source projects, including Cluster API, Metal Cube, and Kamaji, to provision hardware and manage hosted control planes, which are run as pods to save resources and enable rapid iteration.
A key innovation was the development of "an ironic," a Go rewrite of the Ironic provisioning engine, designed to handle the specific complexities of NVIDIA GB200/GB300 racks and ARM64 architectures, which the original Python-based tool struggled to support efficiently.
The platform employs GitOps-driven workflows for management, uses Zveltos for add-on delivery, and integrates AI agents to proactively remediate hardware issues and test API integrations.
Despite challenges such as DHCP storms, BMC firmware quirks, and network topology constraints, the team successfully scaled the infrastructure to 44 MW of capacity, aiming to expand to 200 MW by 2027 while maintaining a single, large Kubernetes cluster for optimal performance and simplicity.

# Main Points

|   # | Main point                                                                                                                                      |
| --: | ----------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | Mistral Compute is a bare metal Kubernetes as a service provider built by Mistral AI to manage its own GPU infrastructure.                      |
|   2 | The team scaled from empty racks to a live production stack in five months, starting in April 2025.                                             |
|   3 | The infrastructure currently manages 5,000 hosts across multiple data centers in France, with 90% being GPU servers.                            |
|   4 | The goal is to scale capacity to 200 MW within the next year and add new NVIDIA SKUs like GB200, GB300, and B300.                               |
|   5 | The architecture relies on open source projects including Cluster API, Metal Cube, Kamaji, and Argo CD.                                         |
|   6 | A custom Compute API serves as a single REST entry point for all regions, translating requests into Kubernetes custom resources.                |
|   7 | Talos Linux is used for day-zero bootstrapping of the management cluster to establish a self-managed GitOps setup.                              |
|   8 | An MCP server was added to the Compute API to enable agent-driven testing and integration against the live software stack.                      |
|   9 | Managed Cluster resources encapsulate business logic, bootstrapping etcd, TLS certificates, and S3 backups for disaster recovery.               |
|  10 | Kamaji is used to run Kubernetes control planes as pods in the management cluster, saving resources and enabling fast iteration.                |
|  11 | Managed Node Pool resources define worker replicas, rack targets, and OS images, translating to Cluster API machine templates.                  |
|  12 | Zveltos is used as an add-on manager to deliver CNIs, CoreDNS, and GPU stacks to tenant clusters with drift detection.                          |
|  13 | NVIDIA NVL72 configurations are treated as single rack-scale units, requiring careful management of power, cooling, and NVLink topology.        |
|  14 | NetBox serves as the source of truth for data center topology and inventory, mapping to provisioning custom resources.                          |
|  15 | The team rewrote Ironic in Go as "an ironic" to handle specific BMC quirks and scale to 5,000 nodes efficiently.                                |
|  16 | The custom provisioning engine includes a DAG execution engine for SKU-specific steps, safety gates, and built-in retries.                      |
|  17 | AI agents are deployed to proactively troubleshoot stuck nodes, open tickets, and submit pull requests for code fixes.                          |
|  18 | A custom cloud controller manager allocates VIPs via NetBox to prevent IP theft in multi-tenant BGP environments.                               |
|  19 | KEA DHCP is used with static leases to avoid DHCP storms during large-scale node provisioning.                                                  |
|  20 | Source NAT exhaustion was a major scaling bottleneck, mitigated by monitoring NAT tables and using direct server return.                        |
|  21 | Etcd stability was improved by sharding disk allocations to minimize noisy neighbors on shared storage appliances.                              |
|  22 | Kubelet configuration now hardcodes the node IP flag to prevent incorrect IP selection on multi-interface servers.                              |
|  23 | ARM64 support required custom builds for iPXE and RAM disks, as standard Metal Cube and Ironic focused on x86.                                  |
|  24 | BMC firmware bugs, such as boot order issues, are tested in CI using virtual machines with real BMC images.                                     |
|  25 | Unresponsive BMCs are handled by power-cycling servers via switch PDUs and rebooting BMCs every 24 hours.                                       |
|  26 | A rare issue where crypto-erased SSDs displayed Atari partitions due to low-entropy random data was identified and resolved.                    |
|  27 | Physical infrastructure metrics like water temperature and pressure are integrated into the provisioner to gate server provisioning.            |
|  28 | NVIDIA Envoy Sentinel is used to monitor GPU health, quarantine nodes, and trigger automated remediation or RMA processes.                      |
|  29 | The platform supports flexible storage configurations, including block storage, file systems, and S3, based on tenant needs.                    |
|  30 | Infiniband partition keys and VRF configurations are dynamically managed to segment networks between tenants.                                   |
|  31 | The team prefers single large clusters over multi-cluster setups for operational efficiency, currently hosting around 60 tenant control planes. |

# Video

[![Video thumbnail](https://img.youtube.com/vi/-5gmLoBnfWw/hqdefault.jpg)](https://www.youtube.com/watch?v=-5gmLoBnfWw)

[Watch on YouTube](https://www.youtube.com/watch?v=-5gmLoBnfWw)
