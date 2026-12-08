---
layout: default
title: "Securing Rural Colorado with Open Source:... Maciej Wal, Metropolitan State University of Denver"
nav_order: 187
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Mache Wall, a cybersecurity platform architect at Metropolitan State University of Denver, presented on how the university’s student-led Security Operations Center (SOC) transitioned from a fragile..."
resource: "https://www.youtube.com/watch?v=TUxH_6HW3Zs"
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

Mache Wall, a cybersecurity platform architect at Metropolitan State University of Denver, presented on how the university’s student-led Security Operations Center (SOC) transitioned from a fragile, vendor-dependent setup to a robust, open-source platform running on Kubernetes.
After their previous vendor withdrew support in 2024, Wall rapidly built an initial solution using virtual machines and Raspberry Pi edge devices to continue protecting over 500,000 Coloradans, but recognized the need for scalability and industry-relevant skills.
He subsequently migrated the infrastructure to a cloud-native stack utilizing CNCF projects such as OpenSearch, Keycloak, ArgoCD, and Envoy Gateway, which allowed for automated deployment, better observability via Prometheus, and a zero-trust access model.
Despite technical challenges like shard explosions and low adoption of the new zero-trust features, the platform successfully provided students with hands-on experience in GitOps and incident response, leading to improved employability and the development of a Kubernetes workshop that culminated in deploying a Minecraft server to demonstrate self-healing capabilities.
Wall emphasized that this open-source approach not only secured rural Colorado’s small governments but also bridged the gap between academic training and industry standards, allowing a single staff member to maintain a scalable, ephemeral, and highly automated security platform.

# Main Points

|   # | Main point                                                                                                                                                                                                       |
| --: | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | The Cybersecurity Center at Metropolitan State University of Denver operates a student-led security operations center to train students and protect public sector entities representing over 500,000 Coloradans. |
|   2 | After a vendor withdrew support in March 2024, the platform was rebuilt in 66 days using four virtual machines, WireGuard, OpenSearch, and Raspberry Pi edge devices running Suricata.                           |
|   3 | The initial virtual machine setup was unsustainable for a statewide service due to lack of scalability, manual user management, and the inability to support a single-person team.                               |
|   4 | The platform was migrated to Kubernetes using CNCF projects, including Keycloak for identity, ArgoCD for GitOps, OpenTofu for infrastructure as code, and Fluent Bit for log shipping.                           |
|   5 | A major issue with shard explosions in OpenSearch was resolved by creating a dedicated Kubernetes cluster for the search engine and dropping MDNS alerts before indexing.                                        |
|   6 | Observability was improved by implementing Prometheus and Alertmanager to replace reliance on students reporting issues via Discord.                                                                             |
|   7 | A zero-trust management cluster was built using Envoy, Keycloak, and OPA Gatekeeper to replace manual WireGuard configuration, though it was eventually disabled due to lack of user adoption.                   |
|   8 | Student developers who gained hands-on experience with Kubernetes and GitOps successfully transitioned into industry roles, prompting a pivot to a Kubernetes workshop for broader student training.             |
|   9 | The workshop uses a Minecraft server deployment on Kubernetes to demonstrate GitOps, self-healing, and real-time configuration changes to engage students.                                                       |
|  10 | Other university projects, such as the Colorado Sustainability Hub and Roadrunner Connect Club, utilize CNCF tools like OpenTelemetry, Jaeger, and OpenFeature to improve performance and standardize features.  |
|  11 | The current Centurion 2.0 architecture features Mesh WireGuard, Envoy Gateway, and ephemeral deployments that allow for easy scaling and maintenance by a single staff member.                                   |
|  12 | The platform relies on open source projects to provide affordable security services to rural Colorado communities with limited IT resources.                                                                     |
|  13 | Maintenance as a team of one is managed by automating processes, ensuring ephemeral infrastructure, and testing thoroughly to handle upgrades and patches efficiently.                                           |
|  14 | The team has learned to restrict the use of AI-generated code in the cluster to maintain security and stability.                                                                                                 |
|  15 | The current observability stack uses Prometheus and Perses in a separate cluster for monitoring.                                                                                                                 |
|  16 | Edge devices have transitioned from Raspberry Pis to mini PCs with multiple ports to support various applications based on community partner needs.                                                              |

# Video

[![Video thumbnail](https://img.youtube.com/vi/TUxH_6HW3Zs/hqdefault.jpg)](https://www.youtube.com/watch?v=TUxH_6HW3Zs)

[Watch on YouTube](https://www.youtube.com/watch?v=TUxH_6HW3Zs)
