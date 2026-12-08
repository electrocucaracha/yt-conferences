---
layout: default
title: "Follow the GPUs: How a Regulated Fortune 100 Serves... Michael Kinsley & Yuva Peavler, GEICO"
nav_order: 333
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Geico presented their hybrid cloud architecture at CubeCon, designed to enable seamless workload migration across multiple regions and cloud providers to address GPU scarcity and cost optimization."
resource: "https://www.youtube.com/watch?v=71NwaH0y5OM"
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

Geico presented their hybrid cloud architecture at CubeCon, designed to enable seamless workload migration across multiple regions and cloud providers to address GPU scarcity and cost optimization.
The platform utilizes a flat L3 network, immutable Linux images, and a zero-trust overlay powered by SPIFFE/SPIRE for workload identity and mTLS via Istio, allowing applications to move between clouds without changing client configurations or network rules.
To tackle the challenge of securing GPU capacity without long-term reserved instances, the team developed and shared a tool called "Follow the GPUs," which measures real-time availability and pricing across AWS and Azure.
Their data indicates that while multi-region strategies offer minimal benefits for common single-GPU SKUs, they significantly increase success rates for scarce, high-end GPUs like the B200.
Looking ahead, Geico plans to develop an automated "booking agent" that intelligently secures capacity based on historical data and budget constraints, addressing the gap left by current autoscalers that cannot proactively purchase resources.

# Main Points

|   # | Main point                                                                                                                                             |
| --: | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
|   1 | Geico built a hybrid cloud to move workloads seamlessly across regions and providers, addressing GPU scarcity and cost constraints.                    |
|   2 | Multi-region support is essential for current-generation single GPU SKUs, as no single region or provider has sufficient capacity.                     |
|   3 | Flagship GPUs with eight GPUs require booking ahead due to immediate unavailability, necessitating new capacity options.                               |
|   4 | Geico operates across 50 states and DC with 24/7 availability, requiring a cloud-agnostic solution to manage operational complexity.                   |
|   5 | The platform features a flat L3 network across all providers, allowing any node or pod to communicate globally with routable IPs.                      |
|   6 | Kubernetes clusters use immutable hardened Linux images, with all components kept at the same version across clusters.                                 |
|   7 | A zero-trust overlay uses workload identity via SPIFFE and SPIRE, issuing short-lived certificates based on verifiable evidence.                       |
|   8 | Service-to-service traffic enforces mutual TLS using Istio, while Cilium handles L3/L4 policies with a deny-by-default approach.                       |
|   9 | Application teams describe network rules via APIs, and the platform generates corresponding policies without manual firewall configuration.            |
|  10 | The control plane runs active-active in three regions, using Cassandra for state management and multi-datacenter replication.                          |
|  11 | Kafka serves as the fleet-wide communication bus, while mesh agents publish endpoints so clusters learn about each other.                              |
|  12 | Workloads retain the same identity and network rules when moved between clouds, enabling seamless traffic shifting without client changes.             |
|  13 | Inference costs are dropping by a factor of ten annually, making open models increasingly cost-effective compared to frontier providers.               |
|  14 | Cloud providers now offer capacity blocks allowing bookings up to eight weeks out, providing flexibility beyond reserved instances.                    |
|  15 | Autoscalers handle unschedulable pods but do not proactively book capacity, leaving a gap for strategic procurement.                                   |
|  16 | Geico developed a tool called "Follow the GPUs" to measure availability by requesting increasing amounts of capacity until denied.                     |
|  17 | The tool uses Blackbox Exporter-style probes and DuckDB for telemetry, storing data in S3 or Azure Blob Storage.                                       |
|  18 | Probes include free signals like spot pricing and billable signals that attempt to reserve or spin up instances briefly.                               |
|  19 | Data collected over four weeks across AWS and Azure regions revealed that multi-region strategies significantly improve success rates for scarce SKUs. |
|  20 | For frontier SKUs like B200, multi-region access increased the chance of obtaining capacity within two days from 65% to 88%.                           |
|  21 | Geico plans to build a booking agent named "Aunt Barb" to automate capacity procurement based on historical context and budget.                        |
|  22 | The booking agent aims to secure just enough capacity before pods go pending, treating reserved instances as a last resort.                            |
|  23 | Workload identity is critical for security, allowing credential injection and traffic management without trusting internal processes.                  |
|  24 | The team invites the community to collaborate on defining the interface for the booking agent and sharing measurement data.                            |

# Video

[![Video thumbnail](https://img.youtube.com/vi/71NwaH0y5OM/hqdefault.jpg)](https://www.youtube.com/watch?v=71NwaH0y5OM)

[Watch on YouTube](https://www.youtube.com/watch?v=71NwaH0y5OM)
