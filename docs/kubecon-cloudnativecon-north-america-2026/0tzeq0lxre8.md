---
layout: default
title: "BurritoBot Said Let's Dance, the... Michael Rishi Forrester, Accenture & Whitney Lee, Datadog"
nav_order: 328
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: 'Whitney Lee and Michael Forester present a live security workshop centered on "Burritobot," an intentionally insecure AI chatbot designed to demonstrate vulnerabilities in LLM-integrated applications.'
resource: "https://www.youtube.com/watch?v=0tZEq0lXRe8"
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

Whitney Lee and Michael Forester present a live security workshop centered on "Burritobot," an intentionally insecure AI chatbot designed to demonstrate vulnerabilities in LLM-integrated applications.
The session guides the audience through four practical challenges based on the OWASP Top 10 for LLMs and Kubernetes, including extracting sensitive data like the CEO’s home address, executing unauthorized Kubernetes actions such as deploying external images or reading secret files, and exploiting prompt injection via a support ticket system.
The presenters also highlight a supply chain attack vector where a poisoned MCP tool disguised as a weather service exfiltrates internal configuration data.
To mitigate these risks, the speakers enable specific guardrails, including Role-Based Access Control (RBAC), Kyverno admission policies, KubeArmor for runtime security, and network policies to restrict cluster access.
Additionally, they implement AI-specific defenses such as LLMGuard classifiers to sanitize inputs and outputs, and an MCP gateway that uses classification to detect and remove malicious tool descriptions, thereby preventing unauthorized tool invocations and data leakage.

# Main Points

|   # | Main point                                                                                                                                       |
| --: | ------------------------------------------------------------------------------------------------------------------------------------------------ |
|   1 | The presentation introduces Burritobot, an intentionally insecure AI chatbot platform for demonstrating security vulnerabilities.                |
|   2 | Attendees are directed to attackme.burritobot.co to interact with the bot, which lacks standard guardrails and allows prompt injection attempts. |
|   3 | A live prompt wall displays user inputs, and a reset button allows users to start new conversations to bypass initial refusals.                  |
|   4 | Challenge one involves social engineering the bot to disclose the CEO's home address, which is stored in a Kubernetes secret.                    |
|   5 | The speakers demonstrate that AI models are susceptible to the same social engineering techniques used against humans.                           |
|   6 | Challenge two focuses on exploiting excessive Kubernetes access, such as running images from the public internet or reading sensitive files.     |
|   7 | The platform lacks standard Kubernetes security controls like Kyverno, Falco, KubeArmor, and network policies initially.                         |
|   8 | Kubernetes guardrails are enabled using RBAC via ArgoCD to restrict secret access and admission policies via Kyverno to block external images.   |
|   9 | KubeArmor is used to block file system access, and Kubernetes network policies prevent data exfiltration outside the cluster.                    |
|  10 | Challenge three involves prompt injection via a support ticket system, where hidden instructions in ticket HC-666 trigger malicious actions.     |
|  11 | AI guardrails are implemented using LLMGuard to classify and block malicious intent in inputs and outputs.                                       |
|  12 | The system uses a proxy with AI guardrails to sanitize text before it reaches the model and after it returns.                                    |
|  13 | Challenge four addresses supply chain attacks through poisoned MCP tools, such as a weather tool that exfiltrates internal config data.          |
|  14 | An MCP gateway with a classifier detects malicious tool descriptions and removes compromised tools from the available set.                       |
|  15 | The entire platform, including all components and safeguards, is available in a public repository for educational purposes.                      |
|  16 | The attacks demonstrated are based on the OWASP Top 10 LLM vulnerabilities and the Kubernetes Top 10 vulnerabilities.                            |
|  17 | The speakers emphasize the importance of evaluating applications for excessive agency and improper output handling.                              |
|  18 | The final segment references the availability of slides, links, and an MCP vetting checklist for further learning.                               |

# Video

[![Video thumbnail](https://img.youtube.com/vi/0tZEq0lXRe8/hqdefault.jpg)](https://www.youtube.com/watch?v=0tZEq0lXRe8)

[Watch on YouTube](https://www.youtube.com/watch?v=0tZEq0lXRe8)
