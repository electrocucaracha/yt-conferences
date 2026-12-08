---
layout: default
title: "Hardening Kubernetes for GovCloud: A 3-Year Journey to... Artur Beznosyuk & Hanhong Gao, Verkada"
nav_order: 84
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Arthur, a software engineer at Wekada, presented a detailed overview of the company’s journey to achieve FedRAMP Moderate authorization for its Kubernetes-based GovCloud infrastructure."
resource: "https://www.youtube.com/watch?v=rG1Tu4npeWs"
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

Arthur, a software engineer at Wekada, presented a detailed overview of the company’s journey to achieve FedRAMP Moderate authorization for its Kubernetes-based GovCloud infrastructure.
The process, which began in late 2022 and concluded with certification in May 2026, required significant technical adjustments, including the implementation of FIPS 140-3 validated cryptographic modules, custom node images, and full service mesh encryption using mTLS.
Key challenges involved managing vulnerabilities across approximately 70 open-source containers under strict continuous monitoring rules, which necessitated a shift to vendor-provided secure images and automated dependency updates via Renovate to minimize operational load.
Additionally, the team addressed deployment complexities caused by GitHub’s lack of FedRAMP compliance by mirroring repositories to AWS CodeCommit and evolving their deployment tooling to integrate with standard developer workflows, thereby reducing friction and improving ownership.
The presentation highlighted that while the certification process is lengthy and documentation-heavy, delegating compliance tasks to vendors and treating security updates as first-class projects were critical to successfully navigating the bureaucratic and technical hurdles of entering the federal market.

# Main Points

|   # | Main point                                                                                                                                                                                                                       |
| --: | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | The speaker, Arthur, a software engineer at Wekada, presented on the company's journey to achieve FedRAMP Moderate authorization for its GovCloud infrastructure.                                                                |
|   2 | Wekada provides a cloud-managed physical security platform, and FedRAMP certification is required to sell services to US federal agencies.                                                                                       |
|   3 | The certification process began in late 2022 and was officially achieved in May 2026, involving a hybrid approach of building infrastructure in-house while hiring a vendor for documentation and tooling support.               |
|   4 | FedRAMP Revision 5 was noted as documentation-heavy and less suited for modern cloud-native applications compared to the emerging FedRAMP 2.0X framework.                                                                        |
|   5 | A key technical challenge was implementing FIPS 140-3 standards, which required building custom node images using Terraform and the Security Technical Implementation Guide to ensure cryptographic modules were FIPS-validated. |
|   6 | Traffic encryption was enforced by adopting a full service mesh with mutual TLS, requiring the purchase of FIPS-compliant Istio images from a vendor since upstream images did not meet the requirements.                        |
|   7 | Cryptography in containers was managed by updating core libraries in a monorepo to use FIPS-validated versions, with runtime switches implemented for languages like Python to detect GovCloud environments.                     |
|   8 | Vulnerability management required strict continuous monitoring and monthly reporting to sponsor agencies, with exemptions granted only for third-party dependencies or complex migration timelines like upgrading Airflow.       |
|   9 | The team treated vulnerability patching as a first-class project, using Renovate for automated dependency updates and switching to vendors providing images with minimal vulnerabilities to reduce operational load.             |
|  10 | Auto-deployment in production is prohibited by FedRAMP requirements, necessitating human review and approval through a change control board for every deployment.                                                                |
|  11 | GitHub is not FedRAMP Moderate, so the team used AWS CodeCommit in GovCloud as the source for Argo CD, while maintaining GitHub for developer interactions via a mirroring service.                                              |
|  12 | Access to the GovCloud environment is restricted to US citizens and green card holders who must pass background checks, creating a barrier for some team members.                                                                |
|  13 | Initial deployment processes were cumbersome, leading to delayed releases and increased operational load on the GovCloud engineering team due to weekly batch updates and lack of user-friendly tooling.                         |
|  14 | The deployment experience was improved by collaborating with the DevEx team to integrate GovCloud deployments into the standard development lifecycle, allowing teams to trigger and approve deployments directly.               |
|  15 | This shift in ownership and improved tooling helped reduce delays and operational burden, contributing to a more sustainable engineering workflow.                                                                               |
|  16 | The overall journey required significant technical adjustments, extensive documentation, and careful consideration of team composition regarding GovCloud access restrictions.                                                   |

# Video

[![Video thumbnail](https://img.youtube.com/vi/rG1Tu4npeWs/hqdefault.jpg)](https://www.youtube.com/watch?v=rG1Tu4npeWs)

[Watch on YouTube](https://www.youtube.com/watch?v=rG1Tu4npeWs)
