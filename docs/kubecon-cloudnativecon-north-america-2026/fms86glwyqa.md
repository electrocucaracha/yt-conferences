---
layout: default
title: "Life After Strimzi 1.0.0 - Jakub Scholz, Cloudera"
nav_order: 366
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Jakub, a co-founder of Strimzi, presented the project's roadmap following its 1.0 release, emphasizing that the milestone marks a continuation of active development rather than a shift to maintenan..."
resource: "https://www.youtube.com/watch?v=FMS86GLWYQA"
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

Jakub, a co-founder of Strimzi, presented the project's roadmap following its 1.0 release, emphasizing that the milestone marks a continuation of active development rather than a shift to maintenance mode.
Key security enhancements include the integration of cert-manager for certificate management, the ability to disable internal TLS encryption in favor of Kubernetes service account authentication to improve performance and compatibility with service meshes, and the implementation of post-quantum cryptography algorithms via Java 25.
The ecosystem section addressed dependencies on external projects like Cruise Control and Kafka Exporter, leading to the development of internal alternatives such as the "Sova" exporter and the official adoption of a Go language client library.
Additionally, new extensibility features were introduced, including gatekeeper plugins for policy enforcement and an MCP server for AI-driven operational analysis, while the team also deprecated Ingress listeners in favor of the Gateway API and began preparations for the project's graduation to a CNCF top-level status.

# Main Points

|   # | Main point                                                                                                                                                                |
| --: | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | Streamzi 1.0 was released in April, marking a milestone but not the end of development, with active work continuing on new features and improvements.                     |
|   2 | Cert-manager integration is available in the 1.3 release as an early access feature, allowing configuration of cluster and client CAs via cert-manager issuers.           |
|   3 | Internal cluster security is now configurable, enabling users to disable TLS encryption to reduce CPU costs, latency, and enable Kafka zero-copy features.                |
|   4 | Service account tokens provide an alternative authentication mechanism when TLS is disabled, ensuring authorization remains functional for internal components.           |
|   5 | TLS key sizes are configurable in Streamzi 1.3, with the default increased to 4096 bits to meet modern security standards.                                                |
|   6 | Post-quantum cryptography support is being added, starting with ML-KEM key exchange in Java 25 for Streamzi 1.4, with plans to enforce TLS 1.3 in future versions.        |
|   7 | Supply chain security measures include SBOM generation, container signing, CVE scanning, and the addition of build attestation and provenance.                            |
|   8 | Future security plans include disabling unused CAs, securing Kafka Connect and MirrorMaker REST interfaces, and restricting internal account permissions.                 |
|   9 | The Cruise Control project was donated to the Linux Foundation, resolving maintenance issues and enabling new releases with dependency updates.                           |
|  10 | The tiered storage plugin faced compatibility issues with Kafka 4.0 but has since released a version compatible with Kafka 4.4.                                           |
|  11 | Streamzi is developing its own Kafka exporter replacement called Project Sova to address maintenance gaps, while continuing to support the original exporter in parallel. |
|  12 | An official Streamzi Go library is being moved under the Streamzi governance to provide a trusted alternative to the Java API for cloud-native development.               |
|  13 | Gatekeeper plugins introduce a new extension mechanism for enforcing policies or enriching custom resources before and after reconciliation.                              |
|  14 | A Streamzi MCP server is being integrated from the Streams Up project to assist with operational issue analysis, currently offering read-only capabilities.               |
|  15 | The Ingress listener is deprecated in favor of the Gateway API TLS route listener to improve compatibility and stability across different gateways.                       |
|  16 | Auto-rebalancing on imbalance is being developed to detect load distribution issues via Cruise Control and automatically rebalance the cluster.                           |
|  17 | Streamzi is transitioning to UBI 9 micro base images to reduce container size and vulnerability surface area.                                                             |
|  18 | Support for OpenTelemetry push-based metrics is planned to align with industry trends away from Prometheus scraping.                                                      |
|  19 | Streamzi is an incubating project in the CNCF, with graduation to a higher status being a long-term goal.                                                                 |
|  20 | The Streamzi Con conference continues as a community event, with the 2027 edition currently in preparation.                                                               |

# Video

[![Video thumbnail](https://img.youtube.com/vi/FMS86GLWYQA/hqdefault.jpg)](https://www.youtube.com/watch?v=FMS86GLWYQA)

[Watch on YouTube](https://www.youtube.com/watch?v=FMS86GLWYQA)
