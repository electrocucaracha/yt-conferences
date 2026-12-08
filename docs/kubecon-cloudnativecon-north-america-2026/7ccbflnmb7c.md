---
layout: default
title: "Kubernetes The Hard Way -... Lucy Sweet, Anthropic & Sandeep Kanabar, Gen (formerly NortonLifeLock)"
nav_order: 17
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: Lucy and Sandeep present a live demonstration of building a Kubernetes cluster from scratch to reveal the underlying mechanics typically hidden by managed services.
resource: "https://www.youtube.com/watch?v=7ccBflNMb7c"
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

Lucy and Sandeep present a live demonstration of building a Kubernetes cluster from scratch to reveal the underlying mechanics typically hidden by managed services.
They begin by explaining Kubernetes as a distributed reconciliation system, starting with the control plane components: etcd for state storage, the API server as the central gateway for authentication and authorization, and the scheduler and controller manager for driving forward progress.
The presenters emphasize that the API server is the sole component interacting with etcd, while the scheduler assigns pods to nodes and the controller manager ensures the actual state matches the desired state.
To complete the cluster, they set up a worker node using kubelet and containerd, demonstrating how a pod is scheduled, bound to a node, and ultimately executed as a container.
The session concludes by summarizing the pod lifecycle, highlighting that all communication flows through the API server and that understanding these internal reconciliation loops is essential for effectively debugging and scaling complex workloads.

# Main Points

|   # | Main point                                                                                                                                    |
| --: | --------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | Kubernetes is a distributed reconciliation system that uses controllers to align the actual state of the cluster with the desired state.      |
|   2 | The cluster architecture is divided into a control plane for management and a data plane for handling data traffic to pods.                   |
|   3 | The control plane consists of four main components: etcd, the API server, the scheduler, and the controller manager.                          |
|   4 | Etcd is a distributed key-value store that uses Raft consensus to maintain cluster state and select a leader.                                 |
|   5 | The API server is the sole component that communicates directly with etcd, serving as the gateway for all cluster interactions.               |
|   6 | The API server handles authentication, authorization, and validation of requests using client and server certificates for mutual TLS.         |
|   7 | Authentication relies on certificates rather than usernames and passwords, with the admin certificate providing superuser access.             |
|   8 | The controller manager bundles critical controllers, such as the deployment controller, to drive forward progress and reconciliation.         |
|   9 | The scheduler determines which node a pod should run on by evaluating resources, preemption, and spread constraints.                          |
|  10 | A Kubernetes cluster without nodes is non-functional, as nodes are required to execute workloads and provide compute resources.               |
|  11 | The kubelet is the binary responsible for running a Kubernetes node, managing pods, and interacting with the container runtime.               |
|  12 | The kubelet depends on the Container Runtime Interface (CRI) for running containers and the Container Network Interface (CNI) for networking. |
|  13 | Containerd is used as the CRI implementation to run application containers, functioning similarly to Docker in this context.                  |
|  14 | The kubelet registers with the API server to join the cluster and receives pod specifications to execute on the local node.                   |
|  15 | The pod lifecycle begins when the API server stores the pod object in etcd, triggering a watch by the scheduler.                              |
|  16 | The scheduler assigns the pod to a specific node but does not create the pod itself; it only updates the pod's node assignment.               |
|  17 | The kubelet detects the assigned pod and calls the CRI to start the container using Linux processes.                                          |
|  18 | The kubelet reports the pod's running status back to the API server, completing the reconciliation loop.                                      |
|  19 | A pause container is used to set up the network namespace for the pod, ensuring networking persists if the main container restarts.           |
|  20 | Understanding internal Kubernetes components is essential for effectively scaling AI and inference workloads in distributed systems.          |
|  21 | The demo setup was performed entirely offline using Lima to run Linux virtual machines on a Mac, avoiding cloud dependencies.                 |
|  22 | The presenters recommend trying the manual setup to gain a deeper understanding of Kubernetes internals beyond managed services.              |

# Video

[![Video thumbnail](https://img.youtube.com/vi/7ccBflNMb7c/hqdefault.jpg)](https://www.youtube.com/watch?v=7ccBflNMb7c)

[Watch on YouTube](https://www.youtube.com/watch?v=7ccBflNMb7c)
