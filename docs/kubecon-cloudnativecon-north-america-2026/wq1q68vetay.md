---
layout: default
title: "Cloud Native Infrastructure in... Dylan Page, Kashif Khan, Xing Yang, Mesut Oezdil & Alexa Griffith"
nav_order: 248
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "The TAG Infrastructure panel at KubeCon discussed key initiatives addressing cloud native infrastructure challenges for AI workloads, including the Infrastructure Life Cycle, Telco AI Native, and A..."
resource: "https://www.youtube.com/watch?v=WQ1q68vETAY"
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

The TAG Infrastructure panel at KubeCon discussed key initiatives addressing cloud native infrastructure challenges for AI workloads, including the Infrastructure lifecycle, Telco AI Native, and AI for Science projects.
Panelists highlighted the complexity of managing heterogeneous environments, such as edge, IoT, and air-gapped systems, which differ significantly from traditional public cloud models, and emphasized the need for better GPU utilization, efficient routing, and storage optimization to handle spiky AI traffic and high-latency requirements.
A major theme was the cultural and technical collision between distinct communities, such as High-Performance Computing (HPC) and telecommunications, which have historically operated with different automation standards and hardware assumptions compared to cloud native ecosystems.
The discussion also covered the critical importance of GPU slicing and vendor-agnostic resource management to improve economic efficiency, noting that current tools often lack the visibility needed to optimize data movement and topology-aware scheduling.
Finally, the panel addressed the maturation of agent sandbox projects within the CNCF ecosystem, advising that while multiple implementations exist, the TAG’s role is to guide these projects through rigorous security and governance reviews to ensure they meet production-ready standards for end users.

# Main Points

|   # | Main point                                                                                                                                                                                                                               |
| --: | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | The TAG Infrastructure panel discussed cloud native infrastructure initiatives for AI workloads, including infrastructure lifecycle, telco AI, AI for science, and inference infrastructure.                                             |
|   2 | The infrastructure lifecycle white paper addresses managing heterogeneous environments like public, private, edge, and air-gapped systems, moving beyond traditional public cloud models.                                                |
|   3 | Key topics in the lifecycle white paper include cloud provider APIs, declarative versus imperative configuration, on-demand versus continuously reconciled options, and stateful versus stateless workloads.                             |
|   4 | The telco AI native initiative focuses on infrastructure challenges for containerized network functions moving toward AI, addressing heterogeneous hardware, carrier-grade latency, and shared inference across edge and regional sites. |
|   5 | The AI for science white paper distinguishes scientific AI as project-based and university-centric, contrasting with traditional model-centric AI, and highlights the use of Slurm and standard DevOps tools in academic settings.       |
|   6 | Inference infrastructure challenges include model caching, state management, intelligent routing, and the need for durable storage like Redis to maintain routing context during gateway failures.                                       |
|   7 | Data storage requirements vary by AI lifecycle phase: training requires sustained I/O and checkpointing, inference needs low latency and quick model loading, and agents require management of short-term state and long-term memory.    |
|   8 | A major challenge is the cultural collision between cloud native, high-performance computing, and telecommunications communities, which have different approaches to automation and infrastructure management.                           |
|   9 | Efficiency is a critical focus, with experts emphasizing the need to do more with existing resources through better routing, flow control, and mixed workload scheduling to maintain service level objectives.                           |
|  10 | GPU placement and topology are significant concerns, as AI workloads require specific hardware locality to avoid latency penalties and ensure efficient communication between accelerators.                                              |
|  11 | Utilization is identified as the biggest challenge, as finding GPUs is less difficult than effectively slicing and sharing them across multiple workloads in a vendor-agnostic manner.                                                   |
|  12 | Project Hammy is highlighted as a CNCF incubating project that offers effective, vendor-agnostic GPU slicing capabilities compared to options like time slicing or MIG.                                                                  |
|  13 | Cloud native infrastructure struggles with abstracting topology-sensitive resources like GPUs, requiring better visibility into data location and storage saturation to make optimal scheduling decisions.                               |
|  14 | Agent sandboxes face architectural challenges in GPU awareness, as current implementations using gVisor or microVMs may have issues with CUDA and GPU drivers, limiting their applicability for AI agents.                               |
|  15 | The CNCF maturity levels (sandbox, incubating, graduated) help guide project adoption, with the TAG advising maintainers on the requirements for moving projects through these stages.                                                   |
|  16 | The Technical Advisory Board (TAB) provides reference architectures and end user guidance to help organizations, such as universities, migrate from legacy HPC tools like Slurm to cloud native technologies.                            |
|  17 | Panelists encouraged community involvement in projects and initiatives to address gaps in the ecosystem and to help define shared principles for AI infrastructure.                                                                      |

# Video

[![Video thumbnail](https://img.youtube.com/vi/WQ1q68vETAY/hqdefault.jpg)](https://www.youtube.com/watch?v=WQ1q68vETAY)

[Watch on YouTube](https://www.youtube.com/watch?v=WQ1q68vETAY)
