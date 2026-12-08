---
layout: default
title: "Verifiable Execution: Durable Workflows That Cryptographically Prove... Yaron Schneider, Diagrid"
nav_order: 266
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Yaron Schneider, co-creator of Dapr, presents recent advancements in the Dapr 1.19 release, highlighting new building blocks such as binary store, search, and vector database integration, alongside..."
resource: "https://www.youtube.com/watch?v=hVDYlp1x0-o"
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

Yaron Schneider, co-creator of Dapr, presents recent advancements in the Dapr 1.19 release, highlighting new building blocks such as binary store, search, and vector database integration, alongside a 40% improvement in workflow throughput and the introduction of detached workflows.
A central focus of the talk is the critical need for attestation in secure systems, particularly as AI agents increasingly perform high-stakes tasks like financial transactions, where traditional logs and traces are insufficient due to their susceptibility to mutation and tampering.
To address this, Dapr introduces "verifiable execution," a mechanism that cryptographically signs every workflow step using SPIFFE identities and stores them in an append-only, blockchain-like ledger to ensure data integrity.
This system continuously compares current database states against the signed history, automatically quarantining workflows and alerting users if any tampering is detected, whether from man-in-the-middle attacks, malicious code, or direct database manipulation.
Schneider demonstrates this capability with a live demo showing how Dapr detects unauthorized changes to a payment workflow’s data, proving that the platform can provide auditable, tamper-proof execution histories across microservices and agent frameworks.

# Main Points

|   # | Main point                                                                                                                                                                     |
| --: | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
|   1 | Dapr 1.19 introduces new building blocks including binary store for high-velocity file uploads, search for full-text indexing, and vector database support.                    |
|   2 | These new features integrate with Dapr’s existing authentication, observability, and security to provide a secure platform layer for developers.                               |
|   3 | An MCP server for Dapr allows interaction with system state and workflows through prompts, with demos available on the Dapr documentation site.                                |
|   4 | Workflow performance has improved by 40% in throughput compared to Dapr 1.18, enhancing durability and recovery from crashes or cluster shutdowns.                             |
|   5 | Detached workflows allow processes to continue running even after the parent application terminates or is purged, enabling fire-and-forget execution patterns.                 |
|   6 | Access policies can be applied to workflows to enforce authorization checks before execution, which is particularly useful for securing agent-driven actions.                  |
|   7 | Dapr enhances security by capturing the specific container image associated with each application identity during certificate issuance, aiding in CVE exposure tracking.       |
|   8 | The project emphasizes durability to prevent the need for manual state management, allowing developers to focus on business logic rather than infrastructure maintenance.      |
|   9 | Attestation is critical for proving system integrity against pervasive security threats such as supply chain attacks, insider threats, and remote code execution.              |
|  10 | Dapr implements a ledger within its workflow engine to detect data tampering immediately, quarantining compromised workflows and alerting users.                               |
|  11 | This capability is essential for AI agents to ensure they act on verified data and can be audited for compliance, preventing misuse via prompt injection or external breaches. |
|  12 | Logs and traces are insufficient for trust because they are mutable plain text, whereas Dapr’s verifiable execution uses cryptographic signing to ensure integrity.            |
|  13 | Verifiable execution encrypts workflow steps, inputs, and outputs using user-provided certificates and stores them in an append-only event log.                                |
|  14 | The system continuously compares current database states against the previously hashed chain to detect mismatches, triggering quarantine upon tampering detection.             |
|  15 | Cryptographic history signing works across application boundaries, allowing microservices to verify the integrity and identity of upstream services in a chain of execution.   |
|  16 | The solution supports air-gapped environments and requires no online services, persisting all attestation data in user-managed databases.                                      |
|  17 | A live demo demonstrated that modifying database records directly via SQL caused the workflow to fail signature verification and enter quarantine.                             |
|  18 | Dapr provides SDKs for Python, C#, JavaScript, TypeScript, Rust, and Go, enabling immediate adoption of these security and workflow features.                                  |

# Video

[![Video thumbnail](https://img.youtube.com/vi/hVDYlp1x0-o/hqdefault.jpg)](https://www.youtube.com/watch?v=hVDYlp1x0-o)

[Watch on YouTube](https://www.youtube.com/watch?v=hVDYlp1x0-o)
