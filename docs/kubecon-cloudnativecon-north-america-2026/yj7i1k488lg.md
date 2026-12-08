---
layout: default
title: "Securing the Agentic Future: Distributing... Chenyu Zhang, VMware by Broadcom & Yan Wang, Broadcom"
nav_order: 108
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: This presentation by a representative from Bracom outlines how to establish a trusted supply chain for AI agents by treating both the model and the agent sandbox as standardized OCI artifacts manag...
resource: "https://www.youtube.com/watch?v=yJ7i1K488lg"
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

This presentation by a representative from Bracom outlines how to establish a trusted supply chain for AI agents by treating both the model and the agent sandbox as standardized OCI artifacts managed within Harbor.
The speaker argues that current practices, such as downloading loose model files from Hugging Face or running agents with unmanaged credentials, lack the security, versioning, and auditability required for enterprise environments.
To solve this, the talk introduces the "Model Pack" specification, which packages models as OCI images with distinct layers for weights and metadata, enabling features like partial pulls, peer-to-peer distribution via Dragonfly, and native integration with Kubernetes image volumes.
Additionally, the presentation details the "Sandbox Kit" specification, a descriptor embedded in the agent’s OCI image that explicitly defines network, credential, and volume permissions, ensuring that agent authority is reproducible and enforceable.
A live demonstration showcases the end-to-end workflow, including syncing models from Hugging Face into Harbor, scanning and signing the artifacts, and deploying them to a Kubernetes cluster where the agent operates strictly within the defined policy boundaries, thereby unifying model and agent governance under a single registry infrastructure.

# Main Points

|   # | Main point                                                                                                                                                                                                    |
| --: | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | An AI agent consists of two artifacts: the model it acts on and the sandbox it acts in, both requiring a trusted supply chain similar to containers.                                                          |
|   2 | The model chain involves packaging models as OCI artifacts via Model Pack, while the agent chain uses sandbox kits to define authority and audit capabilities.                                                |
|   3 | Currently, models are often distributed as loose files without provenance, revision pinning, or scanning, leading to security and operational issues.                                                         |
|   4 | Model Pack is a vendor-neutral CNCF project that defines how models are packaged as OCI artifacts, allowing any compliant registry to store and pull them.                                                    |
|   5 | A Model Pack artifact includes a manifest, configuration with model facts like parameters and license, and typed layers for weights, tokenizer, and documentation.                                            |
|   6 | Best practices for Model Pack include using one weight file per layer to enable partial pulls and P2P distribution, and storing weights as uncompressed data to avoid unnecessary compression overhead.       |
|   7 | Harbor provides model-native metadata, allowing users to view architecture, parameters, model cards, and file trees, integrating models into the same project and policy framework as container images.       |
|   8 | Two paths exist for getting models into Harbor: developers can use the modelctl CLI to build and push artifacts, or platforms can use Hugging Face Model Sync to register endpoints and create sync policies. |
|   9 | Model security in Harbor includes scanning for vulnerabilities like arbitrary code execution and signing artifacts with Cosign, applying the same supply chain controls as container images.                  |
|  10 | Distribution of models can be optimized by setting up a central Harbor instance that syncs from upstream sources and replicates to regional instances, using Dragonfly for P2P layer sharing among nodes.     |
|  11 | Kubernetes image volumes, now a stable feature, allow pods to pull model packs from Harbor by digest, replacing slower init container downloads and supporting air-gapped environments.                       |
|  12 | Agent security risks include prompt injection leading to remote code execution and dynamic asset fetching with elevated privileges, necessitating strict sandboxing.                                          |
|  13 | The Docker Sandbox Kit is a new spec that defines agent authority as a plain OCI image with a descriptor annotation, specifying allowed network destinations, credentials, and volumes.                       |
|  14 | The sandbox kit enforces a rule where agents can only access resources explicitly listed in the descriptor, preventing unauthorized actions and enabling admission control.                                   |
|  15 | Harbor hosts the sandbox kit, agent images, and models in the same project, allowing for unified scanning, signing, and policy enforcement across the entire agent stack.                                     |
|  16 | Admission control in Harbor can enforce that agents only pull from Harbor, verify signatures against Cosign references, and restrict egress to approved destinations.                                         |
|  17 | Harbor provides audit logs detailing who pulled which tools and when, ensuring accountability and traceability for agent actions.                                                                             |
|  18 | The ecosystem includes general runtime isolation, egress logging, and short-lived credentials, with Harbor providing profile trust and admission control enforcement.                                         |
|  19 | A proposal has been opened in the Harbor community to support Model Pack in the next major release, integrating these capabilities into the core platform.                                                    |

# Video

[![Video thumbnail](https://img.youtube.com/vi/yJ7i1K488lg/hqdefault.jpg)](https://www.youtube.com/watch?v=yJ7i1K488lg)

[Watch on YouTube](https://www.youtube.com/watch?v=yJ7i1K488lg)
