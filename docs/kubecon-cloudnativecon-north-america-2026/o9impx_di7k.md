---
layout: default
title: "Guardrails, Not Gatekeepers: Envoy Gateway in the Enterprise - Matthew Slater"
nav_order: 211
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Matt from JPMorgan Chase’s Kubernetes platform engineering team discusses the strategic integration of Gateway API into large, regulated enterprises, emphasizing a shift from restrictive gatekeepin..."
resource: "https://www.youtube.com/watch?v=o9iMPx_dI7k"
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

Matt from JPMorgan Chase’s Kubernetes platform engineering team discusses the strategic integration of Gateway API into large, regulated enterprises, emphasizing a shift from restrictive gatekeeping to guiding users with clear guardrails.
He highlights the critical need for threat modeling to identify specific risks, such as blocking direct access to Envoy patch and extension policies, while maintaining a shared policy library that provides consistent, actionable remediation messages for denied admissions.
To address enterprise constraints like Terraform-based deployment and centralized load balancer management, the team separates load balancing from the Envoy deployment and configures secure defaults that prevent privilege escalation and host networking, allowing users flexibility without compromising security.
Additionally, the presentation details workarounds for complex enterprise identity systems, such as appending arbitrary parameters to authorization endpoints and ensuring the use of private clients with secrets.
Finally, Matt stresses that the API implementation is the easier part, and significant time must be budgeted for comprehensive documentation, examples, and user education to ensure a smooth migration experience from Nginx Ingress to Gateway API.

# Main Points

|   # | Main point                                                                                                                                               |
| --: | -------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | Distinguish between gatekeepers that deny requests and guardrails that provide actionable remediation instructions.                                      |
|   2 | The retirement of Nginx Ingress created an urgent deadline to prioritize Gateway API adoption over backlog items.                                        |
|   3 | Enterprise constraints include mandatory Terraform deployment, security reviews by non-experts, and the need to preserve existing Nginx features.        |
|   4 | The goal is to avoid adding complexity while providing documentation and examples to facilitate migration.                                               |
|   5 | Infrastructure providers should offer secure standardized EKS configurations while allowing users to act as cluster operators.                           |
|   6 | Threat modeling should be the first step, using Envoy Gateway documentation to inform cybersecurity processes.                                           |
|   7 | Users must be blocked from creating roles that grant access to EnvoyPatchPolicy and EnvoyExtensionPolicy to prevent malicious XDS configuration changes. |
|   8 | Only these two specific API components should be blocked outright to maintain functionality while ensuring security.                                     |
|   9 | A shared policy library requires every rule to include a message and remedy to ensure consistent user experiences.                                       |
|  10 | Secure defaults should be configured in the Envoy Gateway controller, such as non-root users, no privilege escalation, and no host networking.           |
|  11 | Users should have tools to deploy multiple gateways or ports but lack the ability to override security defaults.                                         |
|  12 | In AWS environments, separate load balancing from Envoy deployment to maintain centralized Terraform control and prevent orphaned resources.             |
|  13 | Configure the Envoy service type as NodePort and template health check and HTTPS ports in Terraform for user-defined target group mapping.               |
|  14 | Work around enterprise identity spec mismatches by appending arbitrary key-value pairs to the authorization endpoint.                                    |
|  15 | Use the resources field to include resource IDs when working with ADFS systems.                                                                          |
|  16 | Client IDs must be private clients with secrets, as public clients do not function correctly in this context.                                            |
|  17 | Budget significant time for user experience, including documentation, testing, and examples ranging from simple to complex cases.                        |
|  18 | Provide live calls and recorded walkthroughs on internal developer platforms to reduce support tickets and churn.                                        |
|  19 | Write constraints down first as a design brief before implementation.                                                                                    |
|  20 | Map roles onto the four-tier RBAC model to align with enterprise identity structures.                                                                    |
|  21 | Integrate security as a design element rather than a final gate.                                                                                         |
|  22 | Ship secure defaults that teams can modify but are inherently safe.                                                                                      |
|  23 | Allocate time for teaching and training, as the API implementation is the easier part compared to user adoption.                                         |

# Video

[![Video thumbnail](https://img.youtube.com/vi/o9iMPx_dI7k/hqdefault.jpg)](https://www.youtube.com/watch?v=o9iMPx_dI7k)

[Watch on YouTube](https://www.youtube.com/watch?v=o9iMPx_dI7k)
