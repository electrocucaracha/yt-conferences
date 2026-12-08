---
layout: default
title: "Kyverno: The Supercharged Future of Cloud Native Policy as Code - Jim Bugwadia, Nirmata"
nav_order: 304
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Governance is defined as the process of establishing and enforcing rules within complex systems, a critical need for Kubernetes environments where platform teams manage policies across development,..."
resource: "https://www.youtube.com/watch?v=_BQq82kouvI"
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

Governance is defined as the process of establishing and enforcing rules within complex systems, a critical need for Kubernetes environments where platform teams manage policies across development, security, and operations.
Kyverno is a framework that simplifies this by allowing users to write Kubernetes policies using a declarative YAML approach, extending native policy types to cover the full resource lifecycle, including admission control, CI/CD pipelines, and runtime enforcement.
The framework offers five native policy types for validating, mutating, generating, and deleting resources, along with image verification for supply chain security and the ability to apply policies to non-Kubernetes manifests like Terraform and Dockerfiles.
To support enterprise-scale management, Kyverno includes fine-grained, time-bound exception management with compensating controls and generates compliance reports in the Open Reports standard format.
The presentation concludes by highlighting upcoming sessions featuring case studies from JP Morgan Chase and AT&T, as well as community events like KyvernoCon and a Contrib Fest.

# Main Points

|   # | Main point                                                                                                                                                             |
| --: | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | Governance is defined as the process of establishing rules and ensuring compliance within complex systems involving multiple teams and roles.                          |
|   2 | In Kubernetes, platform teams provide governance by defining policies as code to share across developers, security, and operations.                                    |
|   3 | Kyverno is a framework that simplifies writing Kubernetes policies using a declarative YAML approach similar to standard manifests.                                    |
|   4 | The framework enforces policies across CI/CD and GitOps pipelines, admission control, and runtime to provide full lifecycle coverage.                                  |
|   5 | Kyverno includes integrated reporting for compliance audits and exception management features required for enterprise environments.                                    |
|   6 | Native Kubernetes policies are limited to admission control, whereas Kyverno extends functionality to apply policies to existing resources throughout their lifecycle. |
|   7 | Additional features provided by Kyverno include image verification, complex checks that look up other systems, and scalable exception management.                      |
|   8 | The framework supports five native policy types: validating, mutating, generating, and deleting resources to maintain cluster health.                                  |
|   9 | Image verification policies support supply chain security use cases such as image signing verification and attestations.                                               |
|  10 | Kyverno has extended its capabilities to apply policies to any JSON or YAML manifest, including Terraform, OpenTofu, and Dockerfiles.                                  |
|  11 | Emerging use cases include applying policies to cloud configurations and AI applications, such as intercepting MCP LLM calls via Envoy integration.                    |
|  12 | Exception management is a native feature that enables governance at scale through fine-grained, time-bound exceptions with compensating controls.                      |
|  13 | Reporting is supported through the open reports standard format, allowing integration with other tools like Trivy and management in any chosen system.                 |
|  14 | Upcoming sessions include talks from JP Morgan Chase and AT&T on using Kyverno at scale.                                                                               |
|  15 | KyvernoCon is scheduled for 3:00 p.m. in the Cloud Native Theater the following day.                                                                                   |
|  16 | A Contrib Fest is planned for Wednesday for those interested in internal workings or contributing to the project.                                                      |
|  17 | The Kyverno team will be present at the Pavilion throughout the conference for discussions.                                                                            |
|  18 | Additional resources and community details are available on the Kyverno.io site.                                                                                       |

# Video

[![Video thumbnail](https://img.youtube.com/vi/_BQq82kouvI/hqdefault.jpg)](https://www.youtube.com/watch?v=_BQq82kouvI)

[Watch on YouTube](https://www.youtube.com/watch?v=_BQq82kouvI)
