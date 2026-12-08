---
layout: default
title: "Zero-Trust Telemetry: Stopping AI-Powered... Chad M. Crowell, Akamai & Diana Todea, VictoriaMetrics"
nav_order: 97
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Chad Croll and Diana Todea present a framework for applying Zero Trust principles to observability pipelines to mitigate AI-powered poisoning attacks, specifically adversarial reward hacking."
resource: "https://www.youtube.com/watch?v=uy7_RsgPf3w"
youtube_stats:
  view_count: 0
  like_count: 2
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

Chad Croll and Diana Todea present a framework for applying Zero Trust principles to observability pipelines to mitigate AI-powered poisoning attacks, specifically adversarial reward hacking.
This attack vector involves injecting benign but misleading text into public API endpoints, which is then ingested by telemetry systems and interpreted as truth by AI agents, potentially leading to harmful automated actions like downgrading vulnerable software versions.
The speakers detail three primary attack paths: tail sampling injection, where manipulated attributes cause critical error traces to be dropped; federation pivots, where compromised metrics with misleading labels propagate through Prometheus instances; and query-driven exfiltration, where broad read access allows sensitive data extraction and agent manipulation.
To defend against these threats, they recommend implementing mutual TLS (mTLS) for workload authentication, enforcing default-deny Kubernetes network policies to limit blast radius, and restricting query access with comprehensive audit trails.
Additionally, they emphasize the importance of runtime monitoring using tools like Falco and Hubble to verify traffic and detect suspicious behavior, ensuring that telemetry data is treated as untrusted input throughout the pipeline.

# Main Points

|   # | Main point                                                                                                                                                 |
| --: | ---------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | Zero Trust principles are applied to observability pipelines to counter AI-powered poisoning attacks that exploit inherent trust assumptions.              |
|   2 | Adversarial reward hacking involves injecting benign but malicious strings into public API endpoints, which telemetry pipelines accept as truth.           |
|   3 | AI agents amplify risks by acting on manipulated telemetry data, such as executing auto-remediation based on false signals.                                |
|   4 | Tail sampling injection allows attackers to manipulate trace attributes, causing critical failures to be classified as routine and dropped from storage.   |
|   5 | Federation pivots occur when compromised scrape targets expose misleading metrics with convincing labels that propagate through Prometheus instances.      |
|   6 | Exporters like Blackbox or SNMP can be abused to probe internal endpoints if destination parameters are not properly restricted.                           |
|   7 | Query-driven exfiltration exploits broad read access to logs and metrics, allowing attackers to extract sensitive data or influence AI agent actions.      |
|   8 | Defense against tail sampling injection requires validating and sanitizing telemetry inputs before sampling decisions are made.                            |
|   9 | Mitigating federation pivots involves authenticating scrapes and restricting the reach of federated data flows.                                            |
|  10 | Preventing query exfiltration requires scoping query access, implementing rate limits, and maintaining audit trails for all data requests.                 |
|  11 | MTLS is used to verify the identity of telemetry senders, though it does not guarantee the truthfulness of the data content.                               |
|  12 | Certificate management requires defining the issuer, identity carried, authorization method, and rotation policies to prevent long-lived credential risks. |
|  13 | Network policies with default deny rules limit the blast radius by restricting telemetry components to only necessary backend connections.                 |
|  14 | Fine-grained access controls and append-only storage with hashing help detect unauthorized queries and post-write data changes.                            |
|  15 | EBPF tools like Hubble verify actual network traffic to ensure policies are enforced at runtime.                                                           |
|  16 | Falco monitors runtime behavior to detect suspicious activities such as unexpected binary execution or Kubernetes API modifications.                       |
|  17 | Observability engineers must treat incoming telemetry as untrusted and protect the integrity of sampling decisions.                                        |
|  18 | Trust should not be automatically extended to data from other monitoring components without source validation.                                             |
|  19 | The entire telemetry pipeline, including instrumentation, receivers, and exporters, must be secured with authentication and least privilege.               |
|  20 | Reference blueprints and labs are available in a GitHub repository for simulating attacks and testing zero trust controls.                                 |
|  21 | OpenTelemetry security guidelines and the Generative Instrumentation Special Interest Group provide recommendations for securing AI agent instrumentation. |

# Video

[![Video thumbnail](https://img.youtube.com/vi/uy7_RsgPf3w/hqdefault.jpg)](https://www.youtube.com/watch?v=uy7_RsgPf3w)

[Watch on YouTube](https://www.youtube.com/watch?v=uy7_RsgPf3w)
