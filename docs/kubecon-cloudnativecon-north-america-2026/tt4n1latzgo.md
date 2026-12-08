---
layout: default
title: "Goodbye Webhooks, Hello CEL: Using Native Validating and Mutating Admission... Greg Bray, Google"
nav_order: 120
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Greg, a Google Cloud customer engineer, presents an overview of Kubernetes admission control mechanisms, contrasting traditional webhooks with native CEL-based policies."
resource: "https://www.youtube.com/watch?v=tt4N1LaTZgo"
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

Greg, a Google Cloud customer engineer, presents an overview of Kubernetes admission control mechanisms, contrasting traditional webhooks with native CEL-based policies.
He explains that while webhooks allow for complex, out-of-process logic, they introduce latency, require TLS management, and pose significant operational risks if certificates fail.
In contrast, Validating and Mutating Admission Policies utilize the Common Expression Language (CEL) to perform in-process evaluations that are significantly faster, safer, and bounded by a strict compute budget to prevent API server crashes.
The talk details the structure of these policies, including match conditions, failure policies, and the use of parameters for dynamic configuration, while highlighting their limitations, such as the inability to reference external data sources or other Kubernetes resources.
Greg also introduces manifest-based static policies, which are loaded from disk before the API server starts, to address the security gap during cluster bootstrapping.
Finally, he recommends using native policies for simple, high-performance rules and leveraging advanced policy engines like Kyverno or Gatekeeper for complex scenarios requiring external data integration, batch scanning, and comprehensive governance tools.

# Main Points

|   # | Main point                                                                                                                                                                       |
| --: | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | Webhooks are out-of-process admission controllers that can introduce latency and require TLS certificate management, posing risks like control plane halts if certificates fail. |
|   2 | Native CEL-based policies run in-process within the API server, offering microsecond-level evaluation speeds and eliminating the need for external network calls.                |
|   3 | Validating Admission Policies (VAPs) allow for declarative validation rules using CEL expressions to deny requests that violate specific conditions.                             |
|   4 | Mutating Admission Policies (MAPs) enable resource modification using declarative apply configurations or imperative JSON patches, with support for re-invocation policies.      |
|   5 | CEL expressions support optional value syntax to safely handle missing fields, improving readability and maintainability compared to guarded boolean logic.                      |
|   6 | Policy bindings link specific policies to resource scopes and can define actions such as deny, warn, or audit upon policy failure.                                               |
|   7 | Parameters allow policies to reference external data sources like ConfigMaps or CRDs, enabling dynamic thresholds and reusable policy definitions across environments.           |
|   8 | Native policies cannot reference external data sources or other Kubernetes resources, limiting their scope to the current API request and previous object state.                 |
|   9 | A CEL cost unit budget of one million units prevents complex expressions from crashing the API server by enforcing a fixed compute limit.                                        |
|  10 | Mutation policies are restricted to modifying only the resource present in the API request and cannot create new resources like network policies.                                |
|  11 | Static manifest-based policies can be loaded from disk before the API server starts, closing the bootstrap security gap for new clusters.                                        |
|  12 | These static policies are invisible in the API, cannot be modified or deleted via standard means, and must end with the static.k8s.io suffix.                                    |
|  13 | Advanced policy engines like Kyverno and Gatekeeper offer features such as batch scanning, CI/CD integration, and access to external data sources that native policies lack.     |
|  14 | Native policies are ideal for simple, high-performance rules, while full policy engines are better suited for complex logic, auditing, and centralized management.               |
|  15 | Safeguards should be implemented to prevent policies from blocking critical system groups and to ensure break-glass procedures are documented for incident response.             |
|  16 | Libraries from projects like KubeScape, Kyverno, and Gatekeeper provide pre-built policy templates that can be easily adopted to accelerate platform engineering efforts.        |

# Video

[![Video thumbnail](https://img.youtube.com/vi/tt4N1LaTZgo/hqdefault.jpg)](https://www.youtube.com/watch?v=tt4N1LaTZgo)

[Watch on YouTube](https://www.youtube.com/watch?v=tt4N1LaTZgo)
