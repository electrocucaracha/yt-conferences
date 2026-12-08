---
layout: default
title: "The Most Boring Talk at... Lev Andelman, Regina Voloshin, Cortney Nickerson & Julie Gunderson"
nav_order: 337
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "This presentation at CubeCon addresses the critical but often overlooked need for disaster recovery and resilience in developer platform components, specifically Backstage, Argo CD, and Kyverno."
resource: "https://www.youtube.com/watch?v=ni_g1jMAmZE"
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

This presentation at CubeCon addresses the critical but often overlooked need for disaster recovery and resilience in developer platform components, specifically Backstage, Argo CD, and Kyverno.
The speakers argue that while production systems are rigorously protected, developer tooling is frequently treated with less care, leading to significant operational risks when these platforms fail.
The session highlights specific failure scenarios, such as the loss of declarative state in Argo CD when applications are created via CLI rather than Git, and the subtle, bidirectional outages caused by Kyverno policy engine failures that can block or silently allow invalid resources.
To mitigate these risks, the presenters recommend adopting best practices like using Git as the single source of truth, implementing policy-as-code with proper audit modes, and establishing clear communication and change-freeze protocols during tooling outages.
The talk concludes by advocating for the use of chaos engineering to proactively test and rehearse recovery procedures, ensuring that organizations can maintain business continuity and developer productivity even when critical platform components experience failures.

# Main Points

|   # | Main point                                                                                                                                                          |
| --: | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | The workshop focuses on disaster recovery for platform engineering components like Backstage, Argo CD, and Kyverno using GitHub Codespaces.                         |
|   2 | Platform engineering is critical in the AI era to manage agent harnesses, provide context, and enforce best practices through policy as code.                       |
|   3 | Backstage resilience requires managing dependencies such as PostgreSQL, version control, authentication, and object storage to prevent data loss.                   |
|   4 | Losing Backstage functionality results in the inability to bootstrap services or maintain organizational best practices, impacting thousands of users.              |
|   5 | Argo CD antipatterns include creating applications via CLI without storing definitions in Git, which loses the declarative source of truth.                         |
|   6 | Best practices for Argo CD include using ApplicationSets, self-managing configuration, and maintaining a bootstrap app to ensure Git is the single source of truth. |
|   7 | Octopus Deploy announced Octood Doctor, a free open-source tool to analyze Argo CD configurations and identify misconfigurations.                                   |
|   8 | Kyverno is a CNCF graduated policy engine that operates at admission to validate, mutate, and generate resources using YAML or CEL.                                 |
|   9 | Kyverno failures can cause delayed outages, total outages, or silent failures where policies appear ready but are not functioning correctly.                        |
|  10 | Teams should start Kyverno policies in audit mode before enforcing them to ensure they work as intended without blocking legitimate traffic.                        |
|  11 | Developer tooling failures should be treated as production incidents because they block critical bugfixes and product launches.                                     |
|  12 | Organizations must establish clear communication paths, ownership, and post-incident reviews for all developer tools, including third-party services.               |
|  13 | Change freezes should be established in advance for specific tool failures to prevent engineers from pushing code into broken pipelines.                            |
|  14 | Chaos engineering techniques, such as killing pods, creating CPU stress, or manipulating time, should be used to test platform resilience.                          |
|  15 | Regularly rehearsing disaster recovery scenarios helps determine appropriate RTO and RPO values for different platform components.                                  |
|  16 | Participants are advised to fork workshop repositories and select the correct configuration in GitHub Codespaces to avoid additional setup steps.                   |
|  17 | Users should delete GitHub Codespaces after the workshop to prevent incurring unnecessary costs.                                                                    |

# Video

[![Video thumbnail](https://img.youtube.com/vi/ni_g1jMAmZE/hqdefault.jpg)](https://www.youtube.com/watch?v=ni_g1jMAmZE)

[Watch on YouTube](https://www.youtube.com/watch?v=ni_g1jMAmZE)
