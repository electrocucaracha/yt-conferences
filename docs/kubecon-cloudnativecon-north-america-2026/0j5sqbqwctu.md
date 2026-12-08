---
layout: default
title: "Pushing Beyond the Breaking... David Porter, Google, Evan Sheng, Anthropic & Ning Liao, Google"
nav_order: 116
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Google and Anthropic have introduced Hypercluster, a new Kubernetes innovation designed to address the unique challenges of large-scale AI workloads, specifically massive scale, diverse capacity ma..."
resource: "https://www.youtube.com/watch?v=0J5SqBQwcTU"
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

Google and Anthropic have introduced Hypercluster, a new Kubernetes innovation designed to address the unique challenges of large-scale AI workloads, specifically massive scale, diverse capacity management, and strict security requirements.
The architecture introduces a split data plane consisting of "control nodes" that represent topology domains like GPU racks or TPU slices, and "runners" that host the actual accelerators and execute workloads.
By having runners communicate only with their respective control nodes rather than directly with the Kubernetes API server, the system significantly reduces control plane traffic and supports clusters with over 100,000 accelerators.
To protect sensitive model weights from operators and cloud service providers, Hypercluster employs a sealed VM mode that utilizes a hardened, minimal operating system and hardware-backed attestation via vTPM to ensure workload integrity before granting access to decryption keys.
Anthropic has successfully adopted this technology for production inference, overcoming integration challenges related to authentication, daemon sets, and networking by implementing custom token services, sidecar containers, and secondary network paths for high-bandwidth traffic.

# Main Points

|   # | Main point                                                                                                                                                                                          |
| --: | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | Ning, a Director of Engineering at Google, introduced Hypercluster, a new Kubernetes innovation developed with Anthropic to address AI-era challenges.                                              |
|   2 | The primary motivations for Hypercluster are massive scale, capacity management across diverse sources, and enhanced node security for model weights.                                               |
|   3 | Traditional Kubernetes struggles with AI workloads due to the high number of nodes, increased API server traffic, and the need for gang scheduling rather than single-node optimization.            |
|   4 | Hypercluster splits the data plane into a Kubernetes data plane and an execution data plane to reduce control plane load and improve scalability.                                                   |
|   5 | The architecture introduces control nodes that represent topology domains, such as GPU racks or TPU slices, which aggregate state and communicate with the API server.                              |
|   6 | Runners are the actual hosts where workloads execute, connected to control nodes via a CRI proxy that intercepts pod requests and forwards them to the appropriate runner.                          |
|   7 | A network tunnel between control nodes and runners ensures standard pod IP routability is maintained despite the distributed execution environment.                                                 |
|   8 | Runners operate on a hardened, minimal lockdown operating system that removes SSH access and unnecessary components to reduce the attack surface.                                                   |
|   9 | A launcher agent on runners implements the receiving side of the CRI protocol, monitors accelerator health, and reports status only to the control node.                                            |
|  10 | A registration service helps runners bootstrap and identify their corresponding control node upon startup.                                                                                          |
|  11 | Model protection is achieved through a sealed VM mode that uses hardware-backed attestation via vTPM to validate workload integrity before allowing access to decryption keys.                      |
|  12 | This attestation process prevents privileged operators from impersonating workloads to steal model weights, as the identity is cryptographically tied to hardware state.                            |
|  13 | Anthropic adopted Hypercluster to manage large-scale inference jobs that span multiple machines and require strict security for valuable model weights.                                             |
|  14 | The abstraction of topology domains as single units reduces the number of nodes and heartbeats, significantly lowering the load on the Kubernetes API server.                                       |
|  15 | Standard Kubernetes assumptions, such as one node equaling one machine, break in Hypercluster, requiring specific adaptations for authentication, daemon sets, and scheduling.                      |
|  16 | Authentication issues were resolved by implementing a new token service on runners to deliver service account tokens that the control node's kubelet cannot reach.                                  |
|  17 | Daemon sets that only reach control nodes were converted into sidecars running directly on runners to ensure necessary monitoring and logging software executes alongside workloads.                |
|  18 | Custom schedulers were updated to read topology annotations on control nodes to build virtual node maps and direct pods to specific runners for interconnect utilization.                           |
|  19 | High-bandwidth traffic, such as large model downloads, is routed through a secondary network to prevent throttling caused by multiplexing all runner traffic through the control node.              |
|  20 | Anthropic developed a workflow to debug sealed mode workloads by running identical unsealed variants in parallel to iterate on issues without direct access.                                        |
|  21 | A build pipeline step signs container images and generates policies that specify allowed digests, ensuring only attested, expected code can access model weights.                                   |
|  22 | Hypercluster has achieved a 64-to-1 reduction in node count for scalability and provides cryptographically attested, sealed execution environments for security.                                    |
|  23 | Anthropic is currently running production inference on Hypercluster and expanding its footprint, while Google has added OpenAI's newest model to Google Cloud's Model Garden using this technology. |
|  24 | Observability in sealed mode remains possible through logs and metrics, with the level of exposure being a customer decision based on the balance between confidentiality and operational needs.    |
|  25 | Security can be further enhanced by combining sealed mode with memory encryption supported by accelerator platforms to protect data in use.                                                         |
|  26 | The team plans to continue collaborating with the community to share learnings on scale, security, and capacity management challenges in AI infrastructure.                                         |

# Video

[![Video thumbnail](https://img.youtube.com/vi/0J5SqBQwcTU/hqdefault.jpg)](https://www.youtube.com/watch?v=0J5SqBQwcTU)

[Watch on YouTube](https://www.youtube.com/watch?v=0J5SqBQwcTU)
