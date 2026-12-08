---
layout: default
title: "Sandboxing on Kubernetes with WebAssembly: A Hands-on... Eric Gregory, Cosmonic & Bailey Hayes, CTO"
nav_order: 7
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: Eric Gregory and Bailey Hayes from Cosmonic presented a workshop on sandboxing Agentic AI using WebAssembly (Wasm) and CNCF Wasm Cloud on Kubernetes.
resource: "https://www.youtube.com/watch?v=1fZf9Q-Gyr8"
youtube_stats:
  view_count: 0
  like_count: 2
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

Eric Gregory and Bailey Hayes from Cosmonic presented a workshop on sandboxing Agentic AI using WebAssembly (Wasm) and CNCF Wasm Cloud on Kubernetes.
They emphasized that traditional isolation methods like containers and microVMs are often "open by default," requiring complex security layering, whereas Wasm operates on a "denied by default" capability model that grants only essential permissions.
The session demonstrated how to deploy an agent with specific tools—such as a custom-built Rust-based cURL, SQLite, and a GitHub triage tool—each isolated in its own sandbox with strictly scoped grants for network hosts and file system paths.
Through live demonstrations, they showed that even known escape techniques, such as malicious redirects or unauthorized file access, are blocked because the runtime enforces these granular capabilities at the binary level.
Additionally, the presenters highlighted the technology's scalability, citing benchmarks where Wasm Cloud achieved millions of concurrent sandboxes on a single host with sub-millisecond latency, proving that Wasm provides both robust security and high density for running untrusted code.

# Main Points

|   # | Main point                                                                                                          |
| --: | ------------------------------------------------------------------------------------------------------------------- |
|   1 | The workshop focuses on sandboxing Agentic AI on Kubernetes using WebAssembly and Wasm Cloud.                       |
|   2 | Workshop materials are available in a GitHub repository with local and GitHub Codespaces options.                   |
|   3 | A sandbox is defined by NIST as an environment for untrusted code with only essential permissions.                  |
|   4 | WebAssembly provides a tiny, portable artifact that is denied by default and requires explicit capability grants.   |
|   5 | Wasm Cloud uses a Kubernetes operator and custom resource definitions to schedule workloads into host pods.         |
|   6 | The system uses NATS for pub-sub messaging to enable microsecond-level sandbox startup times.                       |
|   7 | WebAssembly components are significantly smaller than containers, allowing for high density in a single pod.        |
|   8 | Kubernetes controls like network policies and Cilium remain applicable to Wasm Cloud workloads.                     |
|   9 | Recent AI agent escapes occurred due to allowed permissions rather than isolation breaches.                         |
|  10 | A capability model grants tightly scoped permissions on request, similar to browser permission prompts.             |
|  11 | An agent consists of a harness, model, tools, and storage, each requiring specific grants.                          |
|  12 | The harness and tools are isolated in separate sandboxes to prevent memory mutation or unauthorized access.         |
|  13 | WebAssembly Interface Types define binary-level capabilities and support asynchronous streaming with backpressure.  |
|  14 | The workshop uses a scripted stand-in model to demonstrate that refusals come from sandbox limits, not model logic. |
|  15 | The agent is deployed via kubectl apply as a workload deployment with no initial tools.                             |
|  16 | The cURL tool is built from Rust and granted access to only one specific host and file system path.                 |
|  17 | Known cURL escapes, such as accessing cloud metadata or malicious redirects, are blocked by host-level checks.      |
|  18 | The SQLite tool is granted access to specific database files but cannot open files outside its allowed paths.       |
|  19 | SQLite commands like .shell, attach, and load extension are blocked if they exceed granted capabilities.            |
|  20 | WASI provides standardized interfaces for file system and network access in WebAssembly components.                 |
|  21 | The MCP tool acts as a client to an MCP server, restricted to a single allowed host.                                |
|  22 | The MCP server cannot fetch external URLs or access folders outside its specific grants.                            |
|  23 | The GitHub tool uses a custom non-WASI interface provided by a host component plugin.                               |
|  24 | The GitHub plugin restricts access to specific API paths and handles authentication securely.                       |
|  25 | The agent can triage pull requests and view checks without holding the GitHub token.                                |
|  26 | Wasm Cloud supports scaling to millions of sandboxes on a single host with microsecond cold starts.                 |
|  27 | Benchmarks show high concurrency and low latency, with P99 latency around 1.4 milliseconds.                         |
|  28 | The Wasm Cloud community offers weekly calls, active Slack channels, and public benchmarks for contribution.        |

# Video

[![Video thumbnail](https://img.youtube.com/vi/1fZf9Q-Gyr8/hqdefault.jpg)](https://www.youtube.com/watch?v=1fZf9Q-Gyr8)

[Watch on YouTube](https://www.youtube.com/watch?v=1fZf9Q-Gyr8)
