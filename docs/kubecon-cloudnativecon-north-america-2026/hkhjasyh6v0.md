---
layout: default
title: "GitOps Without You Writing YAML: How Flux Grounds AI Agents in Real... Stefan Prodan, ControlPlane"
nav_order: 247
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "The speaker argues that generating Kubernetes YAML is significantly harder for AI than writing code because YAML lacks the immediate feedback loops available in software development, leading to fre..."
resource: "https://www.youtube.com/watch?v=HkhJaSyh6V0"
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

The speaker argues that generating Kubernetes YAML is significantly harder for AI than writing code because YAML lacks the immediate feedback loops available in software development, leading to frequent hallucinations and configuration errors.
To address this, the Flux project developed a comprehensive ecosystem including a public catalog of Kubernetes API schemas, a command-line tool called Flux Schema for local validation without cluster access, and an MCP server that provides agents with compact, grep-friendly schema information to reduce context bloat.
The team also created specialized agent skills that encode GitOps best practices and incident response procedures, which were rigorously tested using evaluation frameworks and optimized for both state-of-the-art and quantized open-source models.
By combining these tools, the Flux team has successfully enabled AI agents to generate accurate YAML configurations and perform root cause analysis, effectively closing the validation loop and reducing the need for manual YAML writing.

# Main Points

|   # | Main point                                                                                                                                                                                                   |
| --: | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
|   1 | Generating YAML is significantly harder for AI than generating code because YAML is pure data lacking the fast feedback loops and verification tools available for code.                                     |
|   2 | Configuration errors, such as typos in Terraform or command-line tools, cause more major global incidents than code bugs, highlighting the critical need for accurate AI-generated configuration.            |
|   3 | The Flux project developed a plugin system for the Flux CLI to bring validation tooling outside the cluster, enabling static analysis in CI and providing feedback loops for AI agents.                      |
|   4 | Relying solely on LLM training data for YAML generation fails because training data becomes stale, leading to hallucinated fields, incorrect API versions, and confusion between similar resources.          |
|   5 | Using live clusters for AI validation is dangerous due to the lack of a read-only diff verb in the Kubernetes API, requiring write access that poses risks to production environments.                       |
|   6 | Web search is an unreliable method for AI to find correct YAML schemas because outdated blog posts often rank higher than official documentation, leading to incorrect or obsolete configurations.           |
|   7 | Flux Schema is a command-line tool that validates Kubernetes and Flux manifests locally without a cluster, achieving 100% coverage of API semantics and handling specific cases like SOPS encrypted secrets. |
|   8 | An ecosystem catalog was built to store API specs for all CNCF, AWS, and Google controllers, serving as a public service that provides versioned schema data to validation tools.                            |
|   9 | A public MCP server was created to expose the ecosystem catalog to AI agents, reaching one million requests per day and allowing agents to look up current schemas instead of relying on training data.      |
|  10 | Feeding full JSON schemas to LLMs causes context bloat and hallucinations, so a compact, grep-friendly schema format was introduced to allow agents to retrieve only necessary field details.                |
|  11 | High-quality documentation in Custom Resource Definitions (CRDs), specifically Kubebuilder comments, significantly improves AI accuracy by explaining field behaviors and constraints.                       |
|  12 | Evaluations are essential for measuring AI tooling effectiveness, involving running prompts through agents and grading outputs to identify and reduce consistent errors in YAML generation.                  |
|  13 | Agent skills encode GitOps best practices and repository structures, helping AI understand organizational patterns and providing procedures for debugging and incident response.                             |
|  14 | Optimizing skills for smaller, quantized open-source models ensures broader compatibility, as skills that work on limited models also perform well on state-of-the-art models.                               |
|  15 | The Flux roadmap includes Spiffy integration for vendor-neutral workload identity, arbitrary dependency management, and improved OpenTelemetry integration.                                                  |
|  16 | Users are encouraged to contribute to the ecosystem catalog by opening issues for missing controllers, as the project has banned pull requests to streamline the onboarding process for new API specs.       |

# Video

[![Video thumbnail](https://img.youtube.com/vi/HkhJaSyh6V0/hqdefault.jpg)](https://www.youtube.com/watch?v=HkhJaSyh6V0)

[Watch on YouTube](https://www.youtube.com/watch?v=HkhJaSyh6V0)
