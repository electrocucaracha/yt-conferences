---
layout: default
title: "Next Generation DevOps: Reshaping the Cloud Native DevOps Infinity Loop with... Rey Lejano, Red Hat"
nav_order: 165
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: 'Ray Lahanas, a Kubernetes maintainer at Red Hat, presents a framework for integrating AI into the DevOps Infinity Loop to create "Next Generation DevOps." He traces the historical convergence of De...'
resource: "https://www.youtube.com/watch?v=XG4eWNe81Uc"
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

Ray Lahanas, a Kubernetes maintainer at Red Hat, presents a framework for integrating AI into the DevOps Infinity Loop to create "Next Generation DevOps." He traces the historical convergence of DevOps culture and cloud-native technologies, noting that milestones like Docker, Kubernetes, and GitOps made infrastructure programmable and declarative.
Lahanas argues that AI serves as the next foundational substrate, transforming human judgment and repetitive tasks into programmable processes across all phases of the software delivery lifecycle.
The talk details specific AI agent applications for each stage, such as drafting architectural decision records in planning, scaffolding code, automating build pipelines, generating tests, and performing root cause analysis during operations.
Throughout these phases, the core principle remains that while AI accelerates execution and handles structured tasks, humans must retain final accountability by reviewing outputs, enforcing guardrails, and making critical value-based decisions.

# Main Points

|   # | Main point                                                                                                                                                                               |
| --: | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | The DevOps Infinity Loop, created by Dustin Whittle in 2013, represents a continuous cycle where development and operations teams collaborate without a handoff wall.                    |
|   2 | Key phases of the loop include Plan, Code, Build, Test, Release, Deploy, Operate, and Monitor, with feedback from monitoring feeding back into planning.                                 |
|   3 | Historical milestones such as AWS in 2006, Flickr’s frequent deployments in 2009, and the 12 Factor App in 2011 laid the groundwork for cloud-native architectures.                      |
|   4 | Docker’s open-sourcing in 2013 and the publication of "The Phoenix Project" popularized containers and DevOps culture, while the term "cloud native" was coined in a 2013 O'Reilly book. |
|   5 | Kubernetes, first committed in 2014 and released as version 1.0 in 2015, became the de facto standard for container orchestration, enabling declarative and repeatable operations.       |
|   6 | GitOps, coined by Weaveworks, uses Git repositories to manage system state, ensuring changes are reviewed and traceable, which serves as a safe interface for AI agents.                 |
|   7 | AI is positioned as the next substrate in DevOps, making human work programmable by automating repetitive tasks and accelerating feedback loops across all phases.                       |
|   8 | In the Plan phase, AI agents can refine vague requests into user stories and draft architectural decision records, while humans judge value and compliance.                              |
|   9 | In the Code phase, AI agents scaffold code and write unit tests based on project documentation, but humans must review every diff before merging.                                        |
|  10 | In the Build phase, AI agents can generate container files, enforce supply chain policies, and sign artifacts, with humans setting specific base image and security requirements.        |
|  11 | In the Test phase, AI agents generate tests from specifications and triage flaky tests, while humans ensure tests encode the "why" and maintain quality gates.                           |
|  12 | In the Release phase, AI agents draft release notes and assess risk scores, but humans act as the final gate to approve or reject the release based on risk tolerance.                   |
|  13 | In the Deploy phase, AI agents manage progressive rollouts using tools like Argo CD and can trigger rollbacks based on monitored metrics.                                                |
|  14 | In the Operate phase, AI agents perform root cause analysis and execute runbooks to resolve incidents, reducing the need for human intervention during outages.                          |
|  15 | In the Monitor phase, AI agents analyze metrics, logs, and traces to identify issues and draft postmortems, allowing teams to respond to alerts more efficiently.                        |
|  16 | The overarching goal of integrating AI into DevOps is to create a faster loop where AI handles repetitive tasks and humans retain accountability and judgment.                           |

# Video

[![Video thumbnail](https://img.youtube.com/vi/XG4eWNe81Uc/hqdefault.jpg)](https://www.youtube.com/watch?v=XG4eWNe81Uc)

[Watch on YouTube](https://www.youtube.com/watch?v=XG4eWNe81Uc)
