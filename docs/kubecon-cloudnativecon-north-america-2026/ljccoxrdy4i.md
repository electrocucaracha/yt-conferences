---
layout: default
title: "The Operator Calls Are Coming from Inside... Justin O’Leary, Children's Hospital of Philadelphia"
nav_order: 273
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: 'Justin O’Leary, a bioinformatic engineer and security researcher, demonstrates how a "confused deputy" vulnerability in Kubernetes cloud operators allows a user with only basic namespace access to ...'
resource: "https://www.youtube.com/watch?v=LJCCOXRDY4I"
youtube_stats:
  view_count: 124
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

Justin O’Leary, a bioinformatic engineer and security researcher, demonstrates how a "confused deputy" vulnerability in Kubernetes cloud operators allows a user with only basic namespace access to gain full administrative control over an entire cloud organization.
By exploiting operators like GCP’s Config Connector, Azure Service Operator, AWS ACK, and Crossplane, he shows that these tools hold powerful cloud credentials but fail to verify whether the user requesting an action is actually authorized to perform it.
In his demos, he successfully escalated privileges to organization owner or subscription admin levels within minutes by simply submitting YAML files that targeted broader scopes, effectively bypassing standard security controls like RBAC and network policies.
Despite reporting these critical flaws to the respective vendors, O’Leary notes that none of the providers implemented code fixes; instead, they updated documentation to warn users or dismissed the issues as working as intended, leaving the fundamental lack of caller verification unresolved.
He concludes by urging operators to implement admission control checks that validate the caller’s permissions before acting on requests, emphasizing that this 1988-era security concept remains a critical, unaddressed risk in modern cloud infrastructure.

# Main Points

|   # | Main point                                                                                                                                                                  |
| --: | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | Justin O'Leary demonstrated how a namespace user can gain cloud admin access by exploiting Kubernetes operators that hold powerful credentials.                             |
|   2 | The core vulnerability is the "confused deputy" pattern, where an operator acts on user requests without verifying if the user is authorized for the specific target.       |
|   3 | In GCP, Config Connector allows a namespace user to grant themselves organization owner access by applying an IAM Policy Member CRD targeting the entire organization.      |
|   4 | GCP documentation previously instructed users to grant Config Connector owner permissions at the organization level, which enabled the attack.                              |
|   5 | GCP declined a CVE for this issue, citing it as working as intended, and later rewrote documentation to warn about the risk without changing the code.                      |
|   6 | The same flaw exists in Microsoft Azure's Service Operator, where a user can assign the owner role to an identity across the entire subscription.                           |
|   7 | Microsoft's documentation warned that the role assignment resource could enable privilege escalation, yet the security team denied the report demonstrated such escalation. |
|   8 | AWS's ACK operator allows trust policy injection, enabling a user to add external accounts to a role's trust policy, creating a persistent backdoor.                        |
|   9 | AWS responded by directing the researcher to file a GitHub issue, as ACK is open source and not part of their bug bounty program.                                           |
|  10 | Crossplane, a vendor-neutral operator, exhibits the same flaw across GCP, AWS, and Azure, allowing users to modify organization-level access lists.                         |
|  11 | Crossplane changed its security policy to classify this behavior as a non-goal rather than fixing the code, effectively dismissing future reports.                          |
|  12 | Four vendors changed their documentation to describe the risk, but none implemented code fixes to verify the caller's permissions before acting.                            |
|  13 | Existing security controls like RBAC, network policies, and cloud guardrails do not prevent this attack because the operator itself holds the necessary permissions.        |
|  14 | A peer-reviewed study flagged over 300 of 2,200 scanned operators as potentially vulnerable to similar cross-namespace reference issues.                                    |
|  15 | The recommended fix for operator developers is to verify the caller using subject access reviews and authorize references instead of trusting raw strings.                  |
|  16 | Operator users should audit which operators hold cloud credentials and ensure they check the caller's identity before executing privileged actions.                         |
|  17 | The research highlights that shared responsibility models are insufficient when the vendor's own operator code fails to validate user intent.                               |
|  18 | The vulnerability persists because operators are designed to self-serve resources, creating a conflict between usability and security validation.                           |
|  19 | The attack is difficult to detect in logs because the cloud logs show the operator acting legitimately, while Kubernetes logs show routine user activity.                   |
|  20 | The researcher did not submit pull requests for fixes, focusing instead on documenting the pattern and explaining why vendors should address it.                            |
|  21 | The fundamental issue is that operators treat user-provided targets as trusted inputs without checking if the user has permission to modify those specific resources.       |
|  22 | This flaw has existed for nearly 40 years, dating back to Norm Hardy's 1988 description of the confused deputy problem.                                                     |
|  23 | The solution requires operators to fail close when they cannot verify the caller's authorization for the specific resource being modified.                                  |

# Video

[![Video thumbnail](https://img.youtube.com/vi/LJCCOXRDY4I/hqdefault.jpg)](https://www.youtube.com/watch?v=LJCCOXRDY4I)

[Watch on YouTube](https://www.youtube.com/watch?v=LJCCOXRDY4I)
