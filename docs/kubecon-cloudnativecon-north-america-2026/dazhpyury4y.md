---
layout: default
title: "Rego Without Borders: Breaking Down Language Barriers for Security... Philip Conrad, Apple, Inc"
nav_order: 298
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: 'Philip Conrad, a software engineer at Apple and Open Policy Agent (OPA) maintainer, presented "Rego Without Borders" at KubeCon to highlight a new technical direction for the CNCF graduated project.'
resource: "https://www.youtube.com/watch?v=dazHpYUry4Y"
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

Philip Conrad, a software engineer at Apple and Open Policy Agent (OPA) maintainer, presented "Rego Without Borders" at KubeCon to highlight a new technical direction for the CNCF graduated project.
While OPA has traditionally been used for cloud authorization via sidecars or REST API calls, the community increasingly desires embedded authorization where policy decisions are made locally within the application.
To address the challenges of exposing Go-based libraries to other languages, the team leveraged an existing WebAssembly pipeline to create an intermediate representation of Rego rules, known as query plans.
These plans can be compiled into JSON blobs and executed natively by new Swift and Java SDKs, eliminating the need for network calls.
This approach not only improves the debugging experience by keeping execution local but also offers substantial performance benefits for data-heavy authorization policies compared to standard OPA instances.

# Main Points

|   # | Main point                                                                                                                                                                                                             |
| --: | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | The Open Policy Agent is an open source general purpose policy engine and a CNCF graduated project that has been part of the CNCF for over 10 years.                                                                   |
|   2 | Policies in the Open Policy Agent are sets of rules and conditions that define what a program is allowed to do, using structured inputs like JSON or YAML to produce structured outputs called decisions.              |
|   3 | The project has traditionally been deployed as a sidecar for distributed authorization in the cloud, but the community increasingly wants to make decisions closer to the action through embedded authorization.       |
|   4 | Embedding the policy engine directly inside applications is currently easy for Go Lang users via an SDK package that allows spinning up a working instance in two function calls.                                      |
|   5 | Other languages have historically been limited to making REST API calls to remote Open Policy Agent instances because Go does not easily support packaging into static or dynamic libraries.                           |
|   6 | To address language barriers, the team leveraged an existing WebAssembly pipeline to create an intermediate representation for Rego rules known as query plans.                                                        |
|   7 | These query plans break down Rego rules into smaller imperative instructions that implement the logic, such as data lookups and permission scans, and can be generated using the opa build command with a plan target. |
|   8 | Two new projects, Swift OPA and the Java OPA SDK, were introduced this year to natively run these intermediate representation plans for language native policy execution.                                              |
|   9 | A key advantage of native execution is improved debugging experience, allowing developers to determine if issues stem from their code or the evaluator without relying on network calls.                               |
|  10 | Intermediate representation interpreters can be substantially faster than standard Open Policy Agent instances for data-heavy authorization policies, even with existing optimizations.                                |
|  11 | The presenter encourages the community to participate in the Open Policy Agent survey to help drive feature prioritization and bugfixes for the next year.                                                             |

# Video

[![Video thumbnail](https://img.youtube.com/vi/dazHpYUry4Y/hqdefault.jpg)](https://www.youtube.com/watch?v=dazHpYUry4Y)

[Watch on YouTube](https://www.youtube.com/watch?v=dazHpYUry4Y)
