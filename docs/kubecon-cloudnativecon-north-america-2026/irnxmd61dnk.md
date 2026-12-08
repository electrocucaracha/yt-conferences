---
layout: default
title: "Who's Governing the GPU Lane? Policy as Code for AI... Ciara Stacke & Alessandro Fael Garcia, F5"
nav_order: 219
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "This session, presented by Alessandro Falciglia and Kira from the F5 Nginx team, explores the use of Kyverno policy-as-code to govern AI inference workloads in Kubernetes, addressing the limitation..."
resource: "https://www.youtube.com/watch?v=IrNXmd61Dnk"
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

This session, presented by Alessandro Falciglia and Kira from the F5 Nginx team, explores the use of Kyverno policy-as-code to govern AI inference workloads in Kubernetes, addressing the limitations of standard RBAC which lacks the granularity to inspect object contents.
The speakers demonstrate four key scenarios using Nginx Gateway Fabric, showing how Kyverno validating policies can prevent unauthorized cross-namespace model sharing, stop teams from pointing routes to unapproved larger models, enforce cost attribution labels on GPU deployments, and restrict regulated namespaces from setting insecure "fail-open" inference modes.
By leveraging the Common Expression Language (CEL), Kyverno enables fine-grained control over inference pools and HTTP routes, ensuring that only approved models are accessible and that resources are properly tagged for cost tracking.
The presentation concludes with a recommended workflow for implementing these controls, which includes identifying gaps, writing and testing policies, auditing existing code, enforcing new rules, and using the Kyverno policy reporter to identify and clean up pre-existing out-of-policy resources.
All demo code and a working environment are available in the public Nginx-demos/inference-governance-demo repository for attendees to reproduce the scenarios.

# Main Points

|   # | Main point                                                                                                                                                                                             |
| --: | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
|   1 | RBAC in Kubernetes only controls who can create objects, not the specific content or configuration within those objects, which is insufficient for granular AI governance.                             |
|   2 | The session demonstrates using Kyverno, a CNCF policy engine, to inspect and control object contents using Common Expression Language (CEL) for AI inference in Kubernetes.                            |
|   3 | Nginx Gateway Fabric is used as the Gateway API implementation, supporting the inference pool extension to route traffic to different models and GPUs based on metrics.                                |
|   4 | Scenario one addresses tenant isolation by preventing teams from sharing inference pools via reference grants, ensuring only the platform team can share such resources.                               |
|   5 | Kyverno validating policies restrict which object types, such as inference pools versus services, can be shared across namespaces to prevent unauthorized access to sensitive models.                  |
|   6 | Scenario two covers inference routing by ensuring teams only access approved models, using Kyverno to check HTTP routes against a list of allowed models stored in a ConfigMap.                        |
|   7 | Scenario three focuses on cost attribution by enforcing labels like cost center and tier on deployments to prevent unowned GPU usage and ensure proper billing for AI resources.                       |
|   8 | Scenario four ensures reliability by preventing regulated namespaces from setting inference pools to fail open, maintaining a fail-closed default to avoid security risks during outages.              |
|   9 | Kyverno policies are implemented as validating admission policies that deny non-compliant resources with explanatory messages, providing a self-service model with strict guardrails.                  |
|  10 | The Kyverno policy reporter identifies existing resources that are out of policy, allowing teams to audit and clean up non-compliant configurations using deleting policies.                           |
|  11 | The recommended workflow for implementing AI governance involves identifying gaps, writing and testing Kyverno policies, auditing code, enforcing policies, and using the policy reporter for cleanup. |
|  12 | All demo code, policies, and a working environment are available in the Nginx-demos/inference-governance-demo repository for easy deployment and reproduction.                                         |

# Video

[![Video thumbnail](https://img.youtube.com/vi/IrNXmd61Dnk/hqdefault.jpg)](https://www.youtube.com/watch?v=IrNXmd61Dnk)

[Watch on YouTube](https://www.youtube.com/watch?v=IrNXmd61Dnk)
