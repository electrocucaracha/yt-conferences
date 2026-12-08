---
layout: default
title: "SIG Instrumentation In... Catherine Fang, Google, David Ashpole, Google & Stephen Lang, Grafana Labs"
nav_order: 268
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "The Kubernetes SIG Instrumentation, led by engineers from Google and Grafana Labs, focuses on standardizing frameworks for metrics, logs, and traces within the Kubernetes core while maintaining pop..."
resource: "https://www.youtube.com/watch?v=yosEjI99aRE"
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

The Kubernetes SIG Instrumentation, led by engineers from Google and Grafana Labs, focuses on standardizing frameworks for metrics, logs, and traces within the Kubernetes core while maintaining popular subprojects like kube-state-metrics and the Kubernetes mixin.
Recent advancements include the introduction of Prometheus native histograms, which offer superior fidelity and lower memory usage compared to classic histograms, and the graduation of the Kubernetes mixin to GA status to reduce alert fatigue and align release cycles.
The team has also enhanced kube-state-metrics with a new resource state metrics component that utilizes CEL expressions for flexible custom resource querying, alongside improvements to structured and contextual logging for better machine readability.
Looking ahead, the SIG plans to graduate several metrics APIs to GA, explore standardized event routing to mitigate etcd storage issues, and implement context propagation for controllers, while actively seeking contributors to maintain critical projects and deprecating the Prometheus adapter in favor of Keda.

# Main Points

|   # | Main point                                                                                                            |
| --: | --------------------------------------------------------------------------------------------------------------------- |
|   1 | SIG Instrumentation standardizes frameworks for metrics, logs, and traces in the Kubernetes core codebase.            |
|   2 | The SIG maintains popular subprojects including kube-state-metrics, resource-state-metrics, and the Kubernetes mixin. |
|   3 | Individual metric definitions and log lines are owned by their respective component SIGs, not SIG Instrumentation.    |
|   4 | Distributed tracing is available in the API server, etcd, kubelet, and container runtime.                             |
|   5 | All Kubernetes components expose Prometheus endpoints with stability classes defined in help text.                    |
|   6 | The allow-metrics-labels flag controls cardinality by filtering specific label values.                                |
|   7 | Exemplars link metric spikes directly to individual traces for easier investigation.                                  |
|   8 | Auto-generated documentation provides details on metric descriptions, components, and endpoints.                      |
|   9 | The Kubernetes mixin offers dashboards, recording rules, and alert rules based on core metrics.                       |
|  10 | Debug endpoints like statusz and flagsz expose binary versions and command-line flags.                                |
|  11 | Structured and contextual logging are being implemented to enrich logs with machine-readable data.                    |
|  12 | Kube-state-metrics generates Prometheus metrics from Kubernetes API objects without code changes.                     |
|  13 | Resource-state-metrics allows querying custom resource fields using CEL expressions.                                  |
|  14 | Kube-state-metrics version 2.19.1 improved auto-scaling and reduced startup memory usage.                             |
|  15 | The Kubernetes mixin graduated to GA in Kubernetes 1.38 to reduce alert fatigue.                                      |
|  16 | A scrape allowlist manifest and version support matrix align mixin releases with Kubernetes versions.                 |
|  17 | Prometheus native histograms are now beta, offering better fidelity and lower memory usage than classic histograms.   |
|  18 | Several metrics APIs for auto-scaling and kubelet-top are being graduated from beta to GA.                            |
|  19 | Future plans include exploring standardized routing for events to prevent etcd store bloat.                           |
|  20 | Context propagation for tracing between controllers is a proposed enhancement for the next year.                      |
|  21 | Kube-state-metrics version 3 aims to remove dead code and clean up high-cardinality labels.                           |
|  22 | Stable metric guarantees will be strengthened via golden file pre-submits and auto-generated docs.                    |
|  23 | There is a proposal to embed kube-state-metrics as an OpenTelemetry collector.                                        |
|  24 | The Prometheus adapter is being formally deprecated in favor of the Keda project.                                     |
|  25 | Contributors are needed for kube-state-metrics, resource-state-metrics, and metric-server maintenance.                |
|  26 | Cost optimization efforts include pruning zero-value metrics and providing minimal install configurations.            |
|  27 | The scrape allowlist helps users ingest only the metrics used by the mixin to reduce costs.                           |
|  28 | Work is ongoing in Prometheus and OpenTelemetry communities to address metric schema stability.                       |

# Video

[![Video thumbnail](https://img.youtube.com/vi/yosEjI99aRE/hqdefault.jpg)](https://www.youtube.com/watch?v=yosEjI99aRE)

[Watch on YouTube](https://www.youtube.com/watch?v=yosEjI99aRE)
