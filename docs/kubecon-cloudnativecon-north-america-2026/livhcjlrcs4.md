---
layout: default
title: "Authorized? It Depends. - Rita Zhang, David Eads, Micah Hausler, Ben Petersen & Stanislav Láznička"
nav_order: 255
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "This SIG Auth session presents several key advancements in Kubernetes security, beginning with the implementation of conditional authorization to resolve conflicts between authorization and admissi..."
resource: "https://www.youtube.com/watch?v=lIVHcjLrCs4"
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

This SIG Auth session presents several key advancements in Kubernetes security, beginning with the implementation of conditional authorization to resolve conflicts between authorization and admission control layers.
By introducing a new authorizer interface that supports a "maybe" response, the system allows early checks to proceed while deferring object-dependent condition enforcement to the validating admission stage, ensuring safety even if admission plugins are disabled.
The discussion highlights the use of the Cedar policy language for partial evaluation and details a new KEP that enables field and label selector-aware authorization, which became stable in Kubernetes 1.34.
Additionally, the team outlined a KEP for leveraging certificate APIs within the platform, including a new serving certificate signer for services and pods, the ability for webhooks to trust cluster trust bundles, and the automatic mounting of these bundles to replace legacy ConfigMaps.
Further updates include a significant refactoring of the Secret Store CSI driver to improve security by using required three publish and a full rewrite of the sync controller to fix API noise and reliability issues.
The session also covers KEP 6060, which proposes a low-friction, OIDC-like mechanism for authenticating admission webhooks using short-lived, audience-bound tokens to prevent unauthorized access and mitigate risks associated with unauthenticated endpoints.
Finally, the presentation introduces a proposal for request signing, which allows Kubernetes clients to sign HTTP requests using asymmetric or symmetric keys, thereby preventing credential replay attacks and enhancing identity verification for API server interactions.

# Main Points

|   # | Main point                                                                                                                                                                                 |
| --: | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
|   1 | Conditional authorization allows authorizers to return a "maybe" response, deferring final enforcement to validating admission to support object-dependent conditions.                     |
|   2 | This feature solves the problem of access control rules being split between authorization and admission layers, ensuring they remain aligned.                                              |
|   3 | Selector-aware authorization became stable in Kubernetes 1.34, allowing authorizers to evaluate field and label selectors without reading the full request body.                           |
|   4 | Custom Resource Definitions (CRDs) now support declaring selectable fields, enabling stricter permission sets for list and watch operations.                                               |
|   5 | The Cedar authorization policy language, a CNCF project, supports partial evaluation and attribute-based access control, serving as the basis for the conditional authorization prototype. |
|   6 | A new authorizer interface has been introduced that supports "maybe" responses by placing condition references into the request context for later evaluation.                              |
|   7 | If the admission plugin is disabled, the system safely downcasts "maybe" results to deny or no opinion to prevent unauthorized access.                                                     |
|   8 | Condition types include deny, no opinion, and allow conditions, each with a unique ID and optional expression for local or remote evaluation.                                              |
|   9 | A new KEP proposes leveraging certificate APIs in the platform, including a serving certificate signer for services and pods to automate webhook and API service trust.                    |
|  10 | The certificate KEP also enables API objects to trust cluster trust bundles and mounts these bundles into service account volumes, potentially replacing kube-root-ca.crt config maps.     |
|  11 | The Secret Store CSI driver was refactored to use required three publish, improving security by avoiding transitive service account token creation permissions.                            |
|  12 | Recent releases fixed secret syncing issues, and the sync controller was rewritten with a Go-based testing suite to improve reliability and add policy restrictions.                       |
|  13 | KEP 6060 proposes improved authentication for admission webhooks using short-lived, audience-bound tokens to prevent unauthorized workloads from accessing webhook endpoints.              |
|  14 | This mechanism addresses security risks seen in incidents like the Ingress-nginx CVEs by allowing webhooks to reject unauthenticated requests.                                             |
|  15 | Request signing is being explored to prevent credential replay attacks by signing HTTP requests with asymmetric or symmetric keys, ensuring captured requests cannot be reused.            |
|  16 | The request signing KEP aims to allow Kubernetes to validate signatures on API server requests, supporting keys from TPMs, YubiKeys, or pod certificates.                                  |

# Video

[![Video thumbnail](https://img.youtube.com/vi/lIVHcjLrCs4/hqdefault.jpg)](https://www.youtube.com/watch?v=lIVHcjLrCs4)

[Watch on YouTube](https://www.youtube.com/watch?v=lIVHcjLrCs4)
