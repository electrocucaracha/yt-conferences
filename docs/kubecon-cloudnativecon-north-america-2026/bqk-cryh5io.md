---
layout: default
title: "Two Namespaces, One Mesh: Zero-Downtime Releases for an Always-On... Rahul Raj Valia Veetil"
nav_order: 34
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Rahul Raj, a DevOps and Cloud Architect at Etihad Airways, presents a solution to the challenge of zero-downtime releases in the aviation industry, where operational platforms must remain continuou..."
resource: "https://www.youtube.com/watch?v=bQk-cRyH5io"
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

Rahul Raj, a DevOps and Cloud Architect at Etihad Airways, presents a solution to the challenge of zero-downtime releases in the aviation industry, where operational platforms must remain continuously available.
The proposed architecture utilizes Istio service mesh within a Kubernetes environment to manage two distinct namespaces representing the current live version and the candidate version, allowing for seamless traffic routing between them.
The deployment process involves a CI/CD pipeline where the database is updated first, followed by the application components, with the new version initially restricted to testers via specific header-based routing rules.
Upon tester approval, the system promotes the new version to production, sending a notification to existing users to save their work before automatically switching traffic and draining the old pods.
This approach ensures that open sessions on the previous version remain stable until they are refreshed, thereby preventing data loss and eliminating downtime during the transition to the new release.

# Main Points

|   # | Main point                                                                                                                                                                           |
| --: | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
|   1 | The speaker, Rahul Raj, is a DevOps and Cloud Architect at Etihad Airways who presented a solution for zero-downtime deployments in the aviation industry.                           |
|   2 | The core challenge involves a three-tier architecture with a static frontend in storage, a Kubernetes-based backend, and a SQL database that requires compatibility during releases. |
|   3 | The solution utilizes Istio service mesh with two namespaces to manage simultaneous live and candidate versions of the application.                                                  |
|   4 | An Istio ingress controller acts as a load balancer, routing traffic between the current live version and the new candidate version based on specific criteria.                      |
|   5 | The infrastructure is built on Azure Cloud, using Application Gateway, Azure Storage for static files, Azure Container Registry for images, and PostgreSQL for the database.         |
|   6 | The CI/CD pipeline is managed through Azure DevOps, where database changes are deployed first after approval, followed by frontend and backend deployments to Kubernetes.            |
|   7 | Istio marks the new version as a candidate, restricting access to specific testers who verify the application before general promotion.                                              |
|   8 | Upon promotion, existing users receive a pop-up notification with a two-minute timer to save their work before the application switches to the new version.                          |
|   9 | The system continuously monitors the application for two to three minutes after the switch to ensure stability before finalizing the deployment.                                     |
|  10 | If failures are detected during monitoring, Istio facilitates a quick rollback to the previous stable version.                                                                       |
|  11 | A header parameter, specifically "channel equal to preview," is passed across frontend, backend, and database channels to route testers to the candidate version.                    |
|  12 | During the transition, open tabs on the old version remain active until the old pods are drained and retired by Istio.                                                               |
|  13 | After the old version is retired, users on the previous version receive an HTTP 426 error and must refresh to access the new version.                                                |
|  14 | The solution has been successfully tested, shipping versions from one to four while verifying that no data was lost during database changes.                                         |
|  15 | A live demo demonstrated the pipeline execution, tester approval, and the automatic scaling down of the old version to zero by Istio.                                                |

# Video

[![Video thumbnail](https://img.youtube.com/vi/bQk-cRyH5io/hqdefault.jpg)](https://www.youtube.com/watch?v=bQk-cRyH5io)

[Watch on YouTube](https://www.youtube.com/watch?v=bQk-cRyH5io)
