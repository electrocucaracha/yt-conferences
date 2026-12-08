---
layout: default
title: "Signed, Sealed, Denied: Attestation-Driven... Chad Swenson, AT&T & Sagar Kundral, Nirmata Inc"
nav_order: 271
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Chad Swenson from AT&T and Sagar Kundral from Nirmata presented a KubeCon session on leveraging signed attestations and Kyverno to enforce supply chain security policies at the Kubernetes admission..."
resource: "https://www.youtube.com/watch?v=ThVJWGRDej8"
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

Chad Swenson from AT&T and Sagar Kundral from Nirmata presented a KubeCon session on leveraging signed attestations and Kyverno to enforce supply chain security policies at the Kubernetes admission level.
They argued that while artifact signing and provenance are essential, they do not inherently constitute deployment approval; instead, platforms must verify this evidence against specific destination requirements, such as mandatory SBOMs for production environments, to ensure compliance.
The speakers detailed an architecture using Sigstore, GitHub Actions, and Kyverno, where policies are written in CEL to evaluate attestation claims, allowing the same image to be admitted in development but denied in production if it lacks specific controls like additional code reviews.
A live demonstration highlighted Kyverno 1.19’s new capability to verify images signed by GitHub’s private Sigstore instance, a feature that previously required manual trust material configuration, and showcased how policy exceptions and organizational identity checks prevent unauthorized deployments.
Finally, they discussed operational best practices, including the importance of caching to reduce latency, the need to retain decision evidence for auditors, and a phased rollout strategy starting with audit mode to minimize disruption while ensuring high availability and proper failure behavior handling.

# Main Points

|   # | Main point                                                                                                                                                                                          |
| --: | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | Chad Swenson from AT&T and Sagar Kundral from Nirmata presented on using signed attestations and Kyverno for Kubernetes platform security.                                                          |
|   2 | The core pattern involves verifying evidence, enforcing deployment destination requirements, and retaining context to explain decisions.                                                            |
|   3 | A valid signature and provenance are useful but do not constitute deployment approval on their own; trusted claims must satisfy specific destination requirements.                                  |
|   4 | Promotion and admission-based policies are complementary; admission gates are necessary because policies may change or evidence may become stale after promotion.                                   |
|   5 | Different environments enforce different levels of proof; for example, development may accept artifacts with only provenance, while production requires a signed Software Bill of Materials (SBOM). |
|   6 | The platform architecture utilizes Sigstore for signing and identity, GitHub Actions for generating in-toto attestations, and Kyverno for policy verification.                                      |
|   7 | Kyverno uses the Common Expression Language (CEL) to evaluate attestation metadata against defined policies for each deployment environment.                                                        |
|   8 | OCI Referrers API ensures that attestations remain discoverable alongside artifacts as they move through registries and copy workflows.                                                             |
|   9 | Kyverno 1.19 introduced the ability to verify images signed by GitHub’s private Sigstore instance, which was previously unsupported.                                                                |
|  10 | Kyverno 1.20 improved performance by compiling CEL policies once, eliminating redundant registry calls via caching, and processing multiple image validating policies in parallel.                  |
|  11 | Benchmark tests showed P50 latency decreased from 990 milliseconds to 96 milliseconds, and registry calls dropped from 14 to 3 in Kyverno 1.20.                                                     |
|  12 | Operational best practices include scoping policy exceptions with owners and expiry dates, and distinguishing between registry unavailability and policy denial.                                    |
|  13 | Production environments require high availability, such as running at least three Kyverno replicas, and proactive monitoring of latency and errors.                                                 |
|  14 | Historical evidence must be captured beyond point-in-time policy reports to answer auditor questions about past admission decisions.                                                                |
|  15 | Rollout should begin in audit mode to review policy reports, remediate shared workflow issues, and identify low-risk applications before enforcing policies broadly.                                |
|  16 | Platform teams should make the compliant path the easiest option for developers and collaborate with maintainers to solve real-world engineering problems.                                          |
|  17 | Attestation discovery can be achieved via OCI Referrers API or directly through GitHub APIs, providing flexibility in verification methods.                                                         |
|  18 | Policy enforcement occurs at the admission time for each individual pod, requiring careful handling of failure behaviors like fail-open in development and fail-closed in production.               |
|  19 | Standardized, vetted reusable workflows are recommended to ensure build integrity, as user-defined commands can compromise provenance trust.                                                        |
|  20 | Compliance automation can extend beyond reports by syncing evidence to SIM databases and generating audit-ready reports for tenants.                                                                |

# Video

[![Video thumbnail](https://img.youtube.com/vi/ThVJWGRDej8/hqdefault.jpg)](https://www.youtube.com/watch?v=ThVJWGRDej8)

[Watch on YouTube](https://www.youtube.com/watch?v=ThVJWGRDej8)
