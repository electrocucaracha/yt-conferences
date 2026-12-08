---
layout: default
title: "Building Better Integration Test Images with... Kathan Kashiparekh & Damini Satya, Salesforce"
nav_order: 264
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Salesforce’s platform team adopted Cloud Native Buildpacks to eliminate the maintenance burden of over 6,000 Docker files used for their internal integration testing framework, Falcon Integration T..."
resource: "https://www.youtube.com/watch?v=73ZRycfxUMA"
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

Salesforce’s platform team adopted Cloud Native Buildpacks to eliminate the maintenance burden of over 6,000 Docker files used for their internal integration testing framework, Falcon Integration Testing (FIT).
By centralizing image building, they shifted responsibility from individual developers to the platform team, allowing developers to simply place test files in designated folders without managing container configurations.
The presentation details four key concepts: build pack basics and builder images for standardized composition, layer caching to significantly reduce build times by isolating dependencies, image extensions to restore Dockerfile-like flexibility for custom OS packages or base images, and the `pack rebase` command to rapidly patch critical vulnerabilities by swapping base images without rebuilding application layers.
This approach not only streamlined the development workflow and improved build speed but also enabled faster security remediation compared to traditional linear Dockerfile caching.
The speakers conclude that while build packs are ideal for organizations with many similar repositories and a dedicated platform team, a mixed model with Dockerfiles may still be necessary for highly specific or legacy use cases.

# Main Points

|   # | Main point                                                                                                                           |
| --: | ------------------------------------------------------------------------------------------------------------------------------------ |
|   1 | Cloud Native Buildpacks graduated as a CNCF project with contributions from 535 developers across 164 organizations.                 |
|   2 | Salesforce adopted buildpacks to centralize test image building, eliminating over 6,000 manually maintained Dockerfiles.             |
|   3 | Buildpacks convert source code into OCI images by inspecting dependencies and assembling layers without requiring Dockerfiles.       |
|   4 | A buildpack consists of a manifest file and two executable scripts for detection and building.                                       |
|   5 | The lifecycle program coordinates the build process through five phases: analyze, detect, restore, build, and export.                |
|   6 | Builder images encapsulate multiple buildpacks, the lifecycle, and a reference to a run image for the final application.             |
|   7 | Layer caching in buildpacks operates at the layer level rather than per instruction, allowing isolated reuse of dependencies.        |
|   8 | Layer metadata defines behavior: launch for runtime inclusion, build for subsequent pack requirements, and cache for volume storage. |
|   9 | Caching significantly reduces build times by reusing dependency layers like Python requirements or Go modules.                       |
|  10 | Image extensions allow users to inject custom Dockerfile instructions, such as installing OS-level packages, into the build process. |
|  11 | Extensions enable swapping run images based on folder structure, providing flexibility while maintaining centralized management.     |
|  12 | Pack rebase allows rapid security fixes by swapping the base image layer while preserving existing application layers.               |
|  13 | Rebase operations are faster than full Dockerfile rebuilds because they do not invalidate the entire image cache.                    |
|  14 | Buildpacks are best suited for organizations with many similar repositories and a platform team to manage the builder.               |
|  15 | Dockerfiles remain preferable for highly specific image customizations that do not fit a standardized buildpack structure.           |
|  16 | Organizations often operate in a mixed mode, using both Dockerfiles and buildpacks depending on use case complexity.                 |
|  17 | Resources like Buildpacks.io, Paketo, and Kpack provide tools and operators for implementing buildpacks in various environments.     |

# Video

[![Video thumbnail](https://img.youtube.com/vi/73ZRycfxUMA/hqdefault.jpg)](https://www.youtube.com/watch?v=73ZRycfxUMA)

[Watch on YouTube](https://www.youtube.com/watch?v=73ZRycfxUMA)
