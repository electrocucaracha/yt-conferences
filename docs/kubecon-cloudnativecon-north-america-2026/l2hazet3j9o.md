---
layout: default
title: "Why Your Monitoring Stack is a Security Risk  - Vinayak Goyal, Anthropic & Graham Helton, Snowflake"
nav_order: 67
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "The video explains a security vulnerability in Kubernetes where the kubelet API’s coarse-grained `nodes/proxy` subresource allows monitoring agents with only `get` permissions to execute arbitrary ..."
resource: "https://www.youtube.com/watch?v=L2HAZET3J9o"
youtube_stats:
  view_count: 0
  like_count: 13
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

The video explains a security vulnerability in Kubernetes where the kubelet APIs coarse-grained `nodes/proxy` subresource allows monitoring agents with only `get` permissions to execute arbitrary commands via WebSockets, as the initial HTTP GET handshake is authorized while the subsequent bidirectional stream bypasses stricter `create` checks.
This flaw enables attackers who gain initial access to a node to leverage misconfigured service accounts to break out of pods and escalate privileges to cluster admin, particularly by targeting privileged containers like kube-proxy.
To address this, Kubernetes introduced fine-grained subresources (such as `nodes/pods`) in version 1.36, allowing administrators to grant specific read-only access without exposing the dangerous `proxy` capability.
The presenters recommend that users inventory their RBAC roles, replace broad `nodes/proxy` permissions with these new specific subresources, and upgrade vendor Helm charts to mitigate the risk.
Additionally, they advise restricting access to the kubelet API through network policies and note that while the WebSocket behavior itself was not changed to avoid complexity, the new authorization model effectively neutralizes the exploit vector.

# Main Points

|   # | Main point                                                                                                                                             |
| --: | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
|   1 | The kubelet API on port 10250 exposes sensitive endpoints like exec, which allows arbitrary command execution within containers.                       |
|   2 | Authentication for kubelet requests involves a token review to identify the user, followed by a subject access review for authorization.               |
|   3 | Authorization maps HTTP methods to RBAC verbs, where GET requests map to the get verb and POST requests map to the create verb.                        |
|   4 | The proxy subresource is derived from the request path, meaning multiple sensitive endpoints share the same coarse-grained permission.                 |
|   5 | Granting nodes proxy get permission can inadvertently allow access to high-risk endpoints if not configured with fine-grained controls.                |
|   6 | WebSockets connections begin with an HTTP GET request, which Kubernetes translates to the get RBAC verb rather than create.                            |
|   7 | This behavior allows attackers with only get permissions to execute commands via WebSockets, bypassing the intended create permission check.           |
|   8 | Commands executed through this WebSocket method are not logged in the same way as standard kubectl exec operations, reducing auditability.             |
|   9 | A potential attack path involves initial access to a node, using a monitoring service account with nodes proxy get to target other pods.               |
|  10 | Attackers can exploit this to run commands in privileged containers, such as kube-proxy, to break out to the host and gain cluster admin access.       |
|  11 | The Kubernetes project introduced fine-grained subresources for non-sensitive paths to allow specific permissions without granting broad proxy access. |
|  12 | The fix maintains backward compatibility by falling back to the proxy subresource if the fine-grained permission check fails.                          |
|  13 | Users are recommended to update RBAC roles to use specific subresources like nodes pods get instead of the broader nodes proxy get.                    |
|  14 | Over 69 Helm charts were identified with this misconfiguration, affecting popular monitoring and telemetry agents.                                     |
|  15 | Vendors are advised to update their charts to use fine-grained permissions to prevent customers from relying on dangerous broad permissions.           |
|  16 | Network policies should be considered to restrict access to the kubelet API and mitigate the risk of unauthorized command execution.                   |
|  17 | The WebSocket authorization quirk was not fixed in the core code to avoid adding complexity to the kubelet's authentication logic.                     |
|  18 | The issue is considered a post-exploitation risk, requiring initial access to the cluster or a node to be exploited.                                   |
|  19 | Detailed technical analysis and a list of affected Helm charts are available in a blog post on the researcher's site.                                  |

# Video

[![Video thumbnail](https://img.youtube.com/vi/L2HAZET3J9o/hqdefault.jpg)](https://www.youtube.com/watch?v=L2HAZET3J9o)

[Watch on YouTube](https://www.youtube.com/watch?v=L2HAZET3J9o)
