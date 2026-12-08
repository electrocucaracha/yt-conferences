---
layout: default
title: "The Missing Front-Door to Your AI Supercomputer –... Mathew Wicks, NVIDIA & Siyuan Zhang, Google"
nav_order: 44
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Kubeflow Workspaces, the second major version of Kubeflow Notebooks, introduces a structured approach to managing AI workloads on Kubernetes by distinguishing between data scientists, ML engineers,..."
resource: "https://www.youtube.com/watch?v=fn_CEETLrQk"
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

Kubeflow Workspaces, the second major version of Kubeflow Notebooks, introduces a structured approach to managing AI workloads on Kubernetes by distinguishing between data scientists, ML engineers, and platform administrators.
The system utilizes two new Custom Resource Definitions, WorkspaceKind and Workspace, to allow admins to define fine-grained access controls, resource limits, and image configurations while providing users with a simplified, UI-driven "shopping cart" experience that abstracts complex Kubernetes details.
Key features include filter rules to prevent incompatible hardware-software pairings, activity rules for automated resource cleanup, and secure mechanisms for launching distributed training and inference jobs directly from the workspace without exposing raw cluster credentials.
The presentation highlights how this evolution addresses the limitations of single-node notebooks in the era of large AI models, enabling seamless hardware switching between GPUs and TPUs and ensuring secure, isolated execution environments.
Finally, the speakers emphasize that Kubeflow Notebooks v1 is nearing end-of-life, urging users to migrate to v2, which offers enhanced security, better resource management, and a roadmap for features like secure SSH access and standalone deployment.

# Main Points

|   # | Main point                                                                                                                                                                                                               |
| --: | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
|   1 | Kubeflow Workspaces is the second major version of Kubeflow Notebooks, released recently after years of development involving over 150 contributors and 60 committers.                                                   |
|   2 | The project distinguishes between three core personas: data scientists, ML engineers, and platform engineers, tailoring features to their specific needs.                                                                |
|   3 | Two new Custom Resource Definition (CRD) types are introduced: WorkspaceKind for admins to define templates and access controls, and Workspace for users to instantiate environments.                                    |
|   4 | A middle layer of options allows admins to define available configurations, such as image types and resource schedules, without requiring users to understand Kubernetes pods or GPU selection.                          |
|   5 | New features include image redirects to manage lifecycle upgrades, filter rules to prevent invalid resource combinations (e.g., AMD images on NVIDIA GPUs), and activity rules to pause or tear down idle workspaces.    |
|   6 | The user interface provides a "shopping cart" view where users select from admin-defined options, with warnings displayed if deprecated images are selected.                                                             |
|   7 | Workspaces evolve to support the AI era by addressing challenges such as models exceeding single-node capacity, accelerator shortages, and the need for secure, non-CLI-based workload orchestration.                    |
|   8 | Security is enhanced through fine-grained access control where admins define role bindings in WorkspaceKind, and the controller creates dedicated service accounts per workspace to limit user access and track actions. |
|   9 | Users can launch distributed AI/ML workloads, such as PyTorch training jobs or Spark data processing, directly from the workspace using the Kubeflow SDK without needing direct cluster access.                          |
|  10 | The system supports easy hardware swapping, allowing users to switch between GPU and TPU resources for training and inference without modifying code, facilitated by libraries like PyTorch TPU.                         |
|  11 | The roadmap includes secure TCP and SSH access via websockets, resource tracking to clean up orphaned jobs, and standalone deployment capabilities that remove the dependency on the Kubeflow Dashboard.                 |
|  12 | Future plans involve per-user isolation, integration with IDE creators like Jupyter, snapshotting and restoring workspaces to pause resources without data loss, and creating new options from existing notebook states. |
|  13 | Kubeflow Notebooks v1 is end-of-life, with security patches available only until April next year, requiring users to migrate to v2 which offers full backward compatibility and improved capabilities.                   |
|  14 | The project remains namespace-based, allowing WorkspaceKind to act as a cluster-level template and Workspace as a namespace-level resource, preserving existing isolation models.                                        |
|  15 | Custom image management is handled by admins modifying WorkspaceKind, with filter rules enabling teams to see only approved options, though in-cluster builds remain a discussion point due to security limitations.     |
|  16 | The community encourages participation from all backgrounds, including Kubernetes contributors and AI engineers, to help address gaps and prioritize features through Slack and weekly meetings.                         |

# Video

[![Video thumbnail](https://img.youtube.com/vi/fn_CEETLrQk/hqdefault.jpg)](https://www.youtube.com/watch?v=fn_CEETLrQk)

[Watch on YouTube](https://www.youtube.com/watch?v=fn_CEETLrQk)
