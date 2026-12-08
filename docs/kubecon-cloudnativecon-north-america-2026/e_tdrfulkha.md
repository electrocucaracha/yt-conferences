---
layout: default
title: "What's New with Kubectl and... Eddie Zaneski, Yugo Kobayashi, Maciej Szulik & Marly Salazar"
nav_order: 130
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "The Kubernetes SIG CLI team, led by Eddie Zaneski and colleagues, presented updates on their CLI tooling, highlighting that Kustomize is currently maintained primarily by a single individual, Hugo ..."
resource: "https://www.youtube.com/watch?v=E_TDRFUlkhA"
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

The Kubernetes SIG CLI team, led by Eddie Zaneski and colleagues, presented updates on their CLI tooling, highlighting that Kustomize is currently maintained primarily by a single individual, Hugo Kobayashi, who urgently needs more contributors to ensure its sustainability.
The team detailed recent enhancements, including Kustomize’s new replacement functions and Helm v4 support, the graduation of the `kubectl rc` feature to stable status, and the introduction of `kYAML` as a backward-compatible hybrid format for parsing.
Future development priorities include transitioning from Speedy to WebSockets, implementing node lifecycle conditions to improve maintenance workflows, and exploring support for multiple kubeconfig files and a new server-side apply command.
Additionally, the team discussed efforts to modernize `kubectl copy` by moving functionality into the container runtime to address security vulnerabilities and improve performance.
The presentation concluded with an invitation for the community to contribute to these projects, emphasizing that while the SIG CLI has a healthy maintainer bench, specific subprojects like Kustomize require immediate attention to avoid potential archival.

# Main Points

|   # | Main point                                                                                                                                                                             |
| --: | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | Kubernetes SIG CLI is responsible for the direction and lifecycle of Kubernetes CLI tooling, including kubectl, Kustomize, and related subprojects.                                    |
|   2 | The official pronunciation of kubectl is "cube control," a fact recently discovered in Kubernetes 1.9 release notes.                                                                   |
|   3 | Kustomize is a command-line tool that modifies manifest YAML files and is bundled with kubectl versions 1.36 and 1.37.                                                                 |
|   4 | A new replacement function in Kustomize allows selecting values from embedded JSON or YAML fields within manifests using field path selectors.                                         |
|   5 | Kustomize added support for Helm V4 in version 5.8.1, while maintaining compatibility with Helm V3.                                                                                    |
|   6 | A bug in Kustomize where the namespace field was not passed to Helm charts if the chart template lacked a namespace in metadata is currently being fixed.                              |
|   7 | Kustomize is preparing an AI contribution guide that requires disclosure of AI usage in pull requests and prohibits AI for PR abstracts and maintainer communication.                  |
|   8 | Kustomize requires more maintainers and contributors to review pull requests, triage issues, and improve documentation, as the current maintainer load is high.                        |
|   9 | The KubeRC feature, which allows setting default flags and command aliasing, has graduated to beta and is considered stable.                                                           |
|  10 | K YAML is a YAML and JSON hybrid format designed to be backward compatible with all YAML parsers to resolve JSON parsing issues.                                                       |
|  11 | The project is transitioning from the unmaintained Speedy library to WebSockets for API communication, with the final piece between the API server and Kubelet still in progress.      |
|  12 | A new node lifecycle working group is introducing conditions to prevent pods from landing on nodes undergoing maintenance, starting with alpha support in kubectl drain.               |
|  13 | An in-progress KEP aims to handle environments with multiple kubeconfig files, with a proof of concept available for community input.                                                  |
|  14 | The team is exploring a new command to replace or complement apply that is server-side by default, though naming remains unresolved.                                                   |
|  15 | Improvements to JSONPath are being considered to support Common Expression Language (CEL) features, although this is less critical in the AI era.                                      |
|  16 | The team plans to move kubectl copy functionality directly into the container runtime to address historical CVEs and path traversal vulnerabilities.                                   |
|  17 | The team seeks anonymized usage data to understand command popularity and improve tooling, while discouraging the addition of new short flags to keep help output clean.               |
|  18 | Contributors are encouraged to join SIG CLI meetings, Slack, or mailing lists, with specific recommendations to work on commands like describe or api-resources for easier onboarding. |
|  19 | Multi-cluster command execution is a desired feature, but challenges remain in aggregating results and managing authentication across different clusters.                              |
|  20 | The team adheres to Unix philosophy, preferring users to chain tools via Bash or terminal multiplexers for multi-cluster tasks rather than building complex native support.            |

# Video

[![Video thumbnail](https://img.youtube.com/vi/E_TDRFUlkhA/hqdefault.jpg)](https://www.youtube.com/watch?v=E_TDRFUlkhA)

[Watch on YouTube](https://www.youtube.com/watch?v=E_TDRFUlkhA)
