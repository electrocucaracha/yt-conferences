---
layout: default
title: "10 Years of Minikube and the Future of Millions of Users - Medya Ghazizadeh, N/A"
nav_order: 356
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Media Ghazizadeh, a top CNCF Kubernetes contributor and former Google engineer, presented a retrospective on Minikube’s first decade, highlighting its growth from 35,000 to 18 million downloads."
resource: "https://www.youtube.com/watch?v=GJZ-__Lti48"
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

Media Ghazizadeh, a top CNCF Kubernetes contributor and former Google engineer, presented a retrospective on Minikube’s first decade, highlighting its growth from 35,000 to 18 million downloads.
He emphasized Minikube’s core philosophy of respecting user freedom of choice, noting that it is the only local Kubernetes tool allowing users to select any container runtime and hypervisor, which enables unique capabilities like running AI workloads on MacBook GPUs.
Ghazizadeh detailed the project’s rigorous engineering practices, including maintaining a custom Linux distribution, extensive cross-platform testing infrastructure, and data-driven benchmarking tools to ensure performance and reliability.
He also discussed the importance of community engagement, internationalization for non-English speakers, and the creation of tools like Triage Party to recognize volunteer contributions.
Finally, he shared his personal journey, including the challenges of burnout and organizational changes at Google, and expressed his vision for Minikube’s future independence from corporate reliance and continued growth through community-driven maintenance.

# Main Points

|   # | Main point                                                                                                                                                                                       |
| --: | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
|   1 | Media Ghazizadeh, a top CNCF Kubernetes contributor with 13 years of experience, led Minikube for seven years, growing it from 35,000 to 18 million downloads.                                   |
|   2 | Minikube, created by Google in 2016, is the most popular local Kubernetes tool, emphasizing user freedom of choice in container runtimes and virtualization technologies.                        |
|   3 | The project supports specialized features for iterative development, such as fast image building, and is the only local tool enabling AI workloads on MacBook GPUs via VM drivers.               |
|   4 | Minikube’s development is divided into four periods: creation (2016-2019), expansion (2019-2023), reorganization (2023-present), and the future, marked by a reduction in full-time maintainers. |
|   5 | Core principles include keeping code simple, protecting users through backward compatibility, making metric-driven decisions, and assuming human error to drive automation.                      |
|   6 | The project prioritizes listening to users through office hours, triage parties, and surveys, which helped identify and fix critical issues like Windows compatibility problems.                 |
|   7 | Minikube aims to serve the "next billion users" by supporting offline usage, slow internet connections, and translation into 13 languages to accommodate non-English speakers.                   |
|   8 | The project maintains its own Linux distribution, Minikube OS, and a massive testing infrastructure spanning 47 VMs across five clouds to test various driver and runtime combinations.          |
|   9 | Rigorous testing with 300 integration tests has helped Kubernetes catch significant regressions that its own testing suite missed due to limited environment coverage.                           |
|  10 | To manage test flakiness and performance, the team developed tools like GoPog for log analysis and benchmarking utilities such as Sisyphus and Time to K8s for data-driven decisions.            |
|  11 | Minikube introduced a preload mechanism to reduce cluster startup time to 13 seconds with VM drivers, addressing performance concerns compared to container-based tools.                         |
|  12 | The project is more than a single codebase, encompassing a GUI, site, OS, and preloads, requiring significant infrastructure management and contribution oversight.                              |
|  13 | In 2025, Minikube was downsized to 1% funding, forcing the lead maintainer to absorb the workload of four to five other people, leading to burnout.                                              |
|  14 | An initiative to reduce reliance on Google’s internal infrastructure faced blockers, such as the lack of necessary storage solutions in public CI/CD systems.                                    |
|  15 | The speaker is leaving Google after nine years but remains committed to Minikube’s vision, advocating for a stronger maintainers bench and independent decision-making.                          |
|  16 | The project has 985 contributors, whose volunteer efforts and dedication, such as fixing critical bugs at 2 a.m., were instrumental in its success and growth.                                   |

# Video

[![Video thumbnail](https://img.youtube.com/vi/GJZ-__Lti48/hqdefault.jpg)](https://www.youtube.com/watch?v=GJZ-__Lti48)

[Watch on YouTube](https://www.youtube.com/watch?v=GJZ-__Lti48)
