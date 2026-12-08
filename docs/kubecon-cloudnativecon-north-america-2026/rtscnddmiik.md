---
layout: default
title: "Platform-First AI Agent Security: Zero-Trust Patterns for Kubernetes - Carlos Santana, AWS"
nav_order: 87
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Carlos Santana, an AWS Specialist Solutions Architect, presents a framework for securing AI agents in enterprise environments by treating them as untrusted tenants within Kubernetes."
resource: "https://www.youtube.com/watch?v=rTsCnDDMiik"
youtube_stats:
  view_count: 0
  like_count: 1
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

Carlos Santana, an AWS Specialist Solutions Architect, presents a framework for securing AI agents in enterprise environments by treating them as untrusted tenants within Kubernetes.
He emphasizes that security is a critical risk mitigation strategy, comparable to insurance, especially given recent zero-day exploits and the lack of visibility in agent operations.
The proposed solution relies on three core pillars: identity, policy, and isolation.
For identity, he advocates using standards like SPIFFE to uniquely identify agents and users, while policy enforcement utilizes open-source projects like Cedar and Dogwood to define temporal and behavioral guardrails.
Isolation is achieved through various levels of sandboxing, ranging from gVisor and Kata Containers to AWS Nitro Sandboxes for hardware-level security.
Santana introduces CROW, a CNCF project that allows developers to declaratively create Kubernetes controllers and custom resources using YAML, simplifying the composition of agent workloads with egress policies and templates.
Additionally, he highlights the use of warm pools in Agent Sandbox to ensure sub-second provisioning of secure micro-VMs, enabling fast and safe execution of agent tasks.
The session concludes with a summary of these patterns—Isolate, Compose, Broker, Deny, and Warm Pools—and directs the audience to a GitHub repository for practical implementation examples.

# Main Points

|   # | Main point                                                                                                                                              |
| --: | ------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | Carlos Santana, an AWS Specialist Solutions Architect, presents on securing AI agents using Kubernetes and open-source standards.                       |
|   2 | Enterprise adoption of AI agents is driven by security concerns and the need for observability rather than just productivity.                           |
|   3 | AI agents should be treated as untrusted tenants requiring strict isolation, identity management, and policy enforcement.                               |
|   4 | Identity management involves distinguishing between the end user and the agent, utilizing standards like SPIFFE for unique identification.              |
|   5 | Policy enforcement uses Cedar and the Dogwood project to define temporal rules, such as limiting execution frequency or specific actions.               |
|   6 | Isolation strategies range from gVisor and Kata Containers to hardware-level isolation via AWS Nitro Sandboxes on EKS.                                  |
|   7 | The CROW project, a CNCF initiative, allows declarative creation of Kubernetes controllers and Custom Resource Definitions using YAML or JSON.          |
|   8 | CROW enables implicit dependency management, automatically ordering resource creation without explicit "depends on" fields.                             |
|   9 | Agent workloads can be defined with specific prompts and restricted network access, such as limiting DNS to api.github.com.                             |
|  10 | GitOps is recommended for managing agent configurations, allowing security teams to compose policies and templates in version control.                  |
|  11 | Agent Sandbox provides warm pools of pre-started pods to reduce latency, enabling sub-second access to isolated environments.                           |
|  12 | Credential brokering prevents exposing secrets to agents by injecting tokens or exchanging credentials during outbound HTTP requests.                   |
|  13 | Network policies, including Layer 7 controls and DNS restrictions, are essential for limiting agent access to specific endpoints.                       |
|  14 | Open Shell, donated to CNCF, supports file-level execution policies and is integrating Cedar as its policy language.                                    |
|  15 | The recommended architecture includes isolating agents, composing resources with CROW, brokering credentials, enforcing policies, and using warm pools. |
|  16 | All discussed tools are built on CNCF projects like Kubernetes, Helm, and Containerd to ensure cloud-provider agnostic standards.                       |
|  17 | A public repository with samples and GitHub Actions pipelines is available for testing these agentic workload patterns.                                 |

# Video

[![Video thumbnail](https://img.youtube.com/vi/rTsCnDDMiik/hqdefault.jpg)](https://www.youtube.com/watch?v=rTsCnDDMiik)

[Watch on YouTube](https://www.youtube.com/watch?v=rTsCnDDMiik)
