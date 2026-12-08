---
layout: default
title: "Stop Templating YAML: Build Configuration Supply Chains with kpt and Porch - Liam Fallon"
nav_order: 318
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: 'Kept utilizes the "configuration as data" principle to manage Kubernetes workloads by treating everything as a Kubernetes resource, similar to how Linux treats everything as a file.'
resource: "https://www.youtube.com/watch?v=s03DB_4Jnpo"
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

Kept utilizes the "configuration as data" principle to manage Kubernetes workloads by treating everything as a Kubernetes resource, similar to how Linux treats everything as a file.
A Kept package is defined as a directory containing nested YAML files and a specific `kept` file that dictates the desired configuration mutations without relying on embedded templating or complex logic within the resources.
The system processes these configurations through a pipeline of KRM functions, which can be selected from a standard library or written using the Python-like Starlark language, allowing for seamless updates and the addition or removal of resources.
This approach enables the creation of orchestrated configuration blueprints for edge deployments, which can be parameterized and pushed to GitOps frameworks like Argo or Flux for deployment across thousands of nodes.
The speaker concludes by inviting the audience to visit the project pavilion on Wednesday morning for a live demonstration, noting that additional resources and YouTube demos are also available.

# Main Points

|   # | Main point                                                                                                                 |
| --: | -------------------------------------------------------------------------------------------------------------------------- |
|   1 | Kept uses the configuration as data principle to configure workloads before deployment on Kubernetes clusters.             |
|   2 | In Kept, everything is treated as a Kubernetes resource, similar to how everything is a file in Linux.                     |
|   3 | A Kept package is a directory containing Kubernetes resources in YAML files, which can be nested within other directories. |
|   4 | The kept file defines the desired configuration and mutations to inject into the KRM resources.                            |
|   5 | Configuration of KRM resources happens in place within the Kept package without using templating or embedded logic.        |
|   6 | Kept uses KRM resources as metadata to configure packages, allowing for seamless modifications and updates.                |
|   7 | Mutations are defined in the kept file as a series of operations, similar to pipes in Linux.                               |
|   8 | Users can write custom KRM functions using a provided SDK to modify resources.                                             |
|   9 | KRM functions are separated from the YAML files and process resources sequentially in a pipeline.                          |
|  10 | Kept reads all YAML in a package into a hash map and passes it through each KRM function in order.                         |
|  11 | Resources can be added or removed during the pipeline process.                                                             |
|  12 | At the end of the pipeline, the modified resources are serialized and written back to the file system.                     |
|  13 | A standard library of KRM functions includes tools for search and replace, setting namespaces, and adding annotations.     |
|  14 | Kept supports Starlark, a Python-like language, for scripting custom configurations.                                       |
|  15 | Kept packages can spawn other Kept packages to create orchestrated configuration blueprints.                               |
|  16 | These blueprints can include configuration parameters for edge deployments.                                                |
|  17 | Configurations can be pushed to DevOps or GitOps frameworks like Argo or Flux.                                             |
|  18 | This approach enables deployment to thousands of edge nodes, demonstrating the power of Kept in large-scale environments.  |
|  19 | Demos of Kept are available on YouTube for further exploration.                                                            |
|  20 | Project resources and slides will be uploaded for attendees to access after the session.                                   |
|  21 | The team invites attendees to visit the project pavilion on Wednesday morning for a live demo.                             |

# Video

[![Video thumbnail](https://img.youtube.com/vi/s03DB_4Jnpo/hqdefault.jpg)](https://www.youtube.com/watch?v=s03DB_4Jnpo)

[Watch on YouTube](https://www.youtube.com/watch?v=s03DB_4Jnpo)
