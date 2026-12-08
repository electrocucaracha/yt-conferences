---
layout: default
title: "Feeling Lost? A Newcomer's Guide to the Gateway API - Ian Rudie, Solo.io & Mike Morris, Microsoft"
nav_order: 20
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Gateway API was developed to address the limitations and maintenance challenges of the original Kubernetes Ingress API, offering a more robust, multi-tenant-safe framework that supports safe delega..."
resource: "https://www.youtube.com/watch?v=7saOJoZ59oI"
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

Gateway API was developed to address the limitations and maintenance challenges of the original Kubernetes Ingress API, offering a more robust, multi-tenant-safe framework that supports safe delegation of control between platform and application teams.
Unlike Ingress, which relied heavily on implementation-specific annotations and lacked a clear separation of concerns, Gateway API utilizes explicit resource references and authorization mechanisms like ReferenceGrants to prevent accidental exposure of internal services and enable scalable, secure traffic management.
The API distinguishes between stable, portable core features and experimental or implementation-specific extensions, allowing organizations to balance immediate needs with long-term portability and flexibility across different cloud providers and Kubernetes distributions.
To ensure consistent behavior across the diverse ecosystem of implementations, Gateway API employs a rigorous conformance testing suite that validates whether projects adhere to the specification, providing users with reliable evidence of feature support and compatibility.
Finally, the presentation highlights the availability of the `ingress-to-gateway` tool to assist in migrating existing Ingress configurations, while emphasizing that the Ingress NGINX project has been archived, urging users to accelerate their adoption of Gateway API to avoid security vulnerabilities and ensure sustainable infrastructure management.

# Main Points

|   # | Main point                                                                                                                                                                                                               |
| --: | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
|   1 | Gateway API was developed to address the limitations and maintenance challenges of the original Ingress API, which suffered from annotation proliferation and a de facto standard implementation.                        |
|   2 | Unlike Ingress, Gateway API has no reference implementation, fostering a competitive ecosystem with over a dozen projects implementing the specification.                                                                |
|   3 | The API is designed for multi-tenancy, allowing platform teams to centralize control of core gateway resources while delegating safe autonomy to application development teams.                                          |
|   4 | A stoplight maturity model helps users assess migration effort, with green indicating straightforward paths, yellow indicating dependencies or trade-offs, and red indicating potential blockers.                        |
|   5 | Key constraints for adoption include whether the deployment is new or a migration, the specific Kubernetes distribution or cloud vendor, and the ability to install implementation-specific Custom Resource Definitions. |
|   6 | Gateway API resources use explicit parent and target references rather than dynamic label selectors to prevent accidental traffic routing to unauthorized or unexpected destinations.                                    |
|   7 | The API distinguishes between stable, portable features and experimental or implementation-specific extensions, allowing teams to balance stability against portability needs.                                           |
|   8 | Multi-tenancy is managed through explicit authorization mechanisms like ReferenceGrant and allowedRoutes, ensuring that cross-namespace attachments are permitted and controlled.                                        |
|   9 | ListenerSets enable the delegation of listener configuration to application teams without granting them direct edit permissions on the shared Gateway resource.                                                          |
|  10 | Troubleshooting requires checking the status field of resources, specifically looking at conditions like Accepted, ResolvedRefs, and Programmed to understand controller actions.                                        |
|  11 | Users must verify that the observedGeneration in the status matches the metadata generation to ensure they are reviewing the current configuration state.                                                                |
|  12 | Conformance testing ensures that different Gateway API implementations behave consistently according to the specification, providing a common basis for comparing vendor support.                                        |
|  13 | The Ingress-Nginx project was archived in March, and users are encouraged to migrate due to ongoing security vulnerabilities and lack of maintenance.                                                                    |
|  14 | The ingress-to-gateway tool is available to help automate the translation of existing Ingress configurations into modern Gateway API resources.                                                                          |
|  15 | Community participation, including opening issues and attending meetings, is encouraged to help define project priorities and address user use cases.                                                                    |

# Video

[![Video thumbnail](https://img.youtube.com/vi/7saOJoZ59oI/hqdefault.jpg)](https://www.youtube.com/watch?v=7saOJoZ59oI)

[Watch on YouTube](https://www.youtube.com/watch?v=7saOJoZ59oI)
