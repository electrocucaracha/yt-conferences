---
layout: default
title: "Containerd: Project Update and Deep Dive - Wei Fu, Microsoft & Samuel Karp, Google"
nav_order: 368
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Containerd maintainers Sam and Wei presented recent project updates at KubeCon, highlighting a shift to a four-month release cadence aligned with Kubernetes to facilitate faster feature adoption."
resource: "https://www.youtube.com/watch?v=FHucrnYRW9o"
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

Containerd maintainers Sam and Wei presented recent project updates at KubeCon, highlighting a shift to a four-month release cadence aligned with Kubernetes to facilitate faster feature adoption.
They introduced a new Long-Term Support (LTS) model with two-year support windows and a year of overlap, ensuring safe upgrade paths by restricting breaking changes to releases immediately following an LTS version.
The 2.4 release features significant improvements, including unprivileged host networking, CRI streaming to handle high-density nodes, and enhanced image handling via a faster GZIP decoder and the recommended use of Stargz (YaoFS) for efficient layer caching and data persistence.
Looking ahead to version 2.5, planned for June 2026, the team aims to introduce a new sandbox runC shim, remove the pause container to save resources, and improve mount management and NRI general availability.
Finally, the maintainers addressed the surge in security reports driven by AI-assisted vulnerability scanning, noting that while 156 reports were received in 2026, only 14 resulted in CVEs, and they have implemented new threat models and AI tools to streamline the triage and patching process.

# Main Points

|   # | Main point                                                                                                                                                      |
| --: | --------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | Containerd shifted to a four-month release cadence aligned with Kubernetes to synchronize feature availability and reduce delays.                               |
|   2 | The project introduced a predictable long-term support (LTS) release cycle with two years of support and one year of overlap between versions.                  |
|   3 | Upgrading between minor versions is now safe, with breaking changes or deprecations restricted to the release immediately following an LTS version.             |
|   4 | A deprecation warning service and node problem detector integration provide visibility into deprecated feature usage to aid remediation.                        |
|   5 | Users can upgrade directly from one LTS version to the next or from a regular release to an LTS, ensuring stable upgrade paths.                                 |
|   6 | Containerd 2.4 supports user namespaces with host networking, allowing unprivileged pods to use host networking in alpha.                                       |
|   7 | The runtime now reports all features to the Kubelet, enabling better decision-making for workloads like gVisor.                                                 |
|   8 | CRI streaming was implemented to return container lists in chunks of up to 5,000 items, preventing Kubelet memory limits on high-density nodes.                 |
|   9 | Image pull performance was improved by limiting unread buffers using a slot-based mechanism to prevent out-of-memory errors.                                    |
|  10 | The built-in GZIP decoder was replaced with a faster implementation, achieving up to 53% speed improvements in decoding benchmarks.                             |
|  11 | A new client option allows downloading missing layer data after garbage collection to enable pushing images back to registries.                                 |
|  12 | The YaoFS storage driver is recommended over overlayfs because it uses a single file per layer, simplifying data persistence and enabling image caching.        |
|  13 | YaoFS allows for easier data flushing to disk and supports pre-building images to skip download and unpack steps on new nodes.                                  |
|  14 | Metrics enhancements include passing tracing context, updating OpenTelemetry configuration, and adding metrics for actual downloaded bytes and cache usage.     |
|  15 | Containerd 2.5 plans include an experimental sandbox runC shim, removal of pause containers, and improved runtime configuration management.                     |
|  16 | Future work involves changing the mount management schema for better reconciliation and using Go libraries for YaoFS conversion to support macOS and Windows.   |
|  17 | The NRI feature is expected to reach general availability in the 2.5 release.                                                                                   |
|  18 | Security reports to Containerd surged to 156 in 2026, compared to 36 total reports from 2020 to 2025, driven by AI-assisted vulnerability scanning.             |
|  19 | Fourteen CVEs were issued in 2026, a significant increase over previous years, though many reports were duplicates or false positives.                          |
|  20 | The project published a threat model and valid security report requirements to help filter out theoretical flaws and hallucinations from AI tools.              |
|  21 | Maintainers use AI skills to process large volumes of security reports and evaluate proof of concepts more efficiently.                                         |
|  22 | Tooling was updated to reduce friction in CI for private security contexts and to improve tracking of report status via browser extensions.                     |
|  23 | The patching process involves writing actionable advisory content, managing embargoes for critical issues, and backporting fixes to up to five active releases. |
|  24 | The maintainers encourage community involvement through Slack, recorded community meetings, and direct engagement after the presentation.                       |

# Video

[![Video thumbnail](https://img.youtube.com/vi/FHucrnYRW9o/hqdefault.jpg)](https://www.youtube.com/watch?v=FHucrnYRW9o)

[Watch on YouTube](https://www.youtube.com/watch?v=FHucrnYRW9o)
