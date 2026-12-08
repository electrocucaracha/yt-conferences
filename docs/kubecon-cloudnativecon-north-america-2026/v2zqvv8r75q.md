---
layout: default
title: "Following the Evidence with HolmesGPT:... David vonThenen, NetApp & Yash Sharma, UiPath"
nav_order: 123
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "In this KubeCon talk, Yash from UiPath presents an experimental evaluation of Holmes GPT for troubleshooting Kubernetes clusters and their underlying infrastructure."
resource: "https://www.youtube.com/watch?v=V2ZQVV8r75Q"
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

In this KubeCon talk, Yash from UiPath presents an experimental evaluation of Holmes GPT for troubleshooting Kubernetes clusters and their underlying infrastructure.
He demonstrates the tool’s capabilities through three specific scenarios: diagnosing a full Postgres database, identifying a "noisy neighbor" cron job consuming excessive CPU, and detecting a cloud provider limitation preventing volume attachment.
By leveraging built-in tools like Prometheus, Loki, and cloud APIs, Holmes GPT investigates these issues and provides root cause analysis with evidence, significantly reducing the manual effort required for debugging.
The speaker also outlines a potential production architecture where Holmes GPT integrates with Slack and Alertmanager, allowing users to request automated fixes via GitHub pull requests.
Finally, he emphasizes critical security best practices, such as maintaining read-only access for the AI agent, enforcing human approval for any infrastructure changes, and using least-privilege tokens to ensure safe deployment.

# Main Points

|   # | Main point                                                                                                                                                                                           |
| --: | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | The speaker presented an experiment on troubleshooting Kubernetes infrastructure using Holmes GPT, an AI tool that integrates with cluster contexts to diagnose issues.                              |
|   2 | The core problem addressed is the difficulty of manually troubleshooting silent errors across multiple layers, including applications, Kubernetes, nodes, storage, and cloud providers.              |
|   3 | Holmes GPT operates by receiving alerts via Slack or CLI, then utilizing a toolset of commands like kubectl, PromQL, and SQL to investigate root causes.                                             |
|   4 | The tool iterates through investigations until it gathers sufficient evidence to provide a root cause analysis and potential fixes.                                                                  |
|   5 | Built-in integrations include Kubernetes, Prometheus, Grafana, Loki, OpenSearch, and cloud provider APIs, with support for custom MCP tools like GitHub.                                             |
|   6 | The first demo involved a Postgres database reaching its 1GB storage limit, causing checkout API errors; Holmes GPT identified the lack of disk space and suggested fixes.                           |
|   7 | The second demo addressed a noisy neighborhood issue where cron jobs consumed excessive CPU, increasing latency; Holmes GPT identified the resource contention despite healthy pod statuses.         |
|   8 | The third demo highlighted a cloud provider limitation where DigitalOcean Kubernetes prevented volume attachment to a 16th pod; Holmes GPT identified this as an external infrastructure constraint. |
|   9 | Holmes GPT runs in read-only mode by default, denying commands that require approval or modify cluster state to ensure safety.                                                                       |
|  10 | A proposed production architecture involves running Holmes GPT as an operator within clusters, connected to Alertmanager via webhooks and a bridge service for Slack integration.                    |
|  11 | The workflow allows users to request AI-generated pull requests for fixes, which must then be reviewed and merged by human developers.                                                               |
|  12 | Security recommendations include using least-privilege tokens, maintaining read-only service accounts, and using trusted or self-hosted models to protect sensitive data.                            |
|  13 | Users are advised to regularly audit logs and not blindly trust AI outputs, as information injection or errors can occur in log data.                                                                |
|  14 | The speaker emphasized that Holmes GPT provides faster and more comprehensive context than manual kubectl debugging, especially for cross-layer infrastructure issues.                               |

# Video

[![Video thumbnail](https://img.youtube.com/vi/V2ZQVV8r75Q/hqdefault.jpg)](https://www.youtube.com/watch?v=V2ZQVV8r75Q)

[Watch on YouTube](https://www.youtube.com/watch?v=V2ZQVV8r75Q)
