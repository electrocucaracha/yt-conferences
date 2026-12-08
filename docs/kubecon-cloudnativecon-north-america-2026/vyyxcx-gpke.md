---
layout: default
title: "Container Builds at Scale with Buildpacks - Joe Kutner, Salesforce"
nav_order: 281
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Joe Kutner, a principal architect at Salesforce, explains how build packs enable organizations to manage container builds at massive scales, ranging from thousands to tens of millions of images, by..."
resource: "https://www.youtube.com/watch?v=vyyXCx-gpKE"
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

Joe Kutner, a principal architect at Salesforce, explains how build packs enable organizations to manage container builds at massive scales, ranging from thousands to tens of millions of images, by transforming source code into well-structured container images without requiring Dockerfiles.
Unlike traditional Dockerfiles, which often result in inefficient, arbitrary layering, build packs create modular, reusable units that map logically to application components, allowing for advanced caching mechanisms and more efficient resource usage.
A key feature highlighted is the "rebase" capability, which allows existing application layers to be lifted and shifted onto new operating system images in milliseconds by directly editing the container registry manifest, thereby avoiding the need to recompile code or redownload dependencies when base images are updated.
Build packs can be implemented locally using the Pack CLI or integrated into CI/CD pipelines through tools like Kpack and Tekton, supporting various languages and runtimes.
The presentation concludes by directing the audience to further resources, including a follow-up talk on Salesforce’s use of build packs for integration testing and the official buildpacks.io site.

# Main Points

|   # | Main point                                                                                                                                                              |
| --: | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | Large commercial platforms like Google Cloud and Heroku manage container builds at the scale of millions or tens of millions using build packs.                         |
|   2 | Build packs are a tool for transforming application source code into a container image without requiring a Dockerfile.                                                  |
|   3 | The resulting container images are well-structured, with layers that map logically to application components rather than being derived from handcrafted Dockerfiles.    |
|   4 | This logical layer structure enables more efficient builds and supports advanced caching mechanisms.                                                                    |
|   5 | Build packs are modular units that encapsulate concerns for specific tools, languages, or runtimes and can be composed to support complex applications.                 |
|   6 | They are reusable across an entire fleet of services, allowing organizations to standardize container builds.                                                           |
|   7 | Build packs are written in higher-level programming languages such as Go, Rust, or Python, rather than relying on shell scripts or DSLs.                                |
|   8 | Using build packs can reduce resource usage and lower the cost to serve applications.                                                                                   |
|   9 | Traditional Dockerfile linear layer caching requires rebuilding and recompiling all images when a base image vulnerability is discovered.                               |
|  10 | Build packs utilize a mechanism called rebase to update images without running a full build.                                                                            |
|  11 | Rebase works by lifting and shifting existing application layers onto a new operating system base due to the clear boundary between OS and application layers.          |
|  12 | The rebase operation runs in milliseconds by directly editing the container image manifest JSON within the registry.                                                    |
|  13 | This process avoids downloading or pushing image layers, resulting in a new immutable container image with a new tag while reusing existing layer tarballs.             |
|  14 | Developers can run build packs locally using the pack CLI, which is available for installation via Homebrew, Windows, or Linux installers.                              |
|  15 | The pack CLI allows users to select from off-the-shelf build packs provided by Heroku, Google, or the open-source Paketo project, or they can write custom build packs. |
|  16 | Alternative methods for running build packs include Kpack, a Kubernetes operator, and integrations with CI/CD systems like Tekton and Spring Boot.                      |
|  17 | Salesforce uses build packs to manage integration test images, a topic covered in a separate talk at the event.                                                         |
|  18 | Additional resources for learning about build packs are available at a kiosk in the Project Pavilion and on the buildpacks.io site.                                     |

# Video

[![Video thumbnail](https://img.youtube.com/vi/vyyXCx-gpKE/hqdefault.jpg)](https://www.youtube.com/watch?v=vyyXCx-gpKE)

[Watch on YouTube](https://www.youtube.com/watch?v=vyyXCx-gpKE)
