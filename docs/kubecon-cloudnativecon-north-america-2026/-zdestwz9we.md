---
layout: default
title: "Cluster API in 15 Minutes. A Primer on Declarative Kubernetes... William Rizzo, Mirantis"
nav_order: 205
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: William Rizzo presents a case for using Cluster API (CAPI) to simplify the management of multiple Kubernetes clusters by treating them as objects within a management cluster.
resource: "https://www.youtube.com/watch?v=-ZdEsTwz9wE"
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

William Rizzo presents a case for using Cluster API (CAPI) to simplify the management of multiple Kubernetes clusters by treating them as objects within a management cluster.
He explains that CAPI utilizes a set of controllers, including core, infrastructure, bootstrap, and control plane providers, to define and provision cluster resources such as machines, machine sets, and machine deployments.
A key concept is that a "machine" represents a promise of a node, creating a reference between the desired definition and the actual infrastructure provider, which can be a virtual machine, cloud instance, or bare metal.
The deployment process follows a specific sequence where the core API creates the intent, the infrastructure provider builds the necessary hosts, and the control plane is established on the first node to ensure etcd raft consensus before scaling out worker nodes.
Rizzo emphasizes the importance of standardized contracts across different infrastructure providers like AWS, Azure, or vSphere, allowing users to deploy clusters with a single command using tools like `clusterctl` and Docker, while noting that while most providers coexist, some bare-metal configurations may face conflicts.

# Main Points

|   # | Main point                                                                                                     |
| --: | -------------------------------------------------------------------------------------------------------------- |
|   1 | Managing multiple Kubernetes clusters involves repetitive tasks that Cluster API (CAPI) aims to simplify.      |
|   2 | CAPI treats clusters as Kubernetes objects within a management cluster.                                        |
|   3 | The system relies on four main controllers: core, infrastructure, bootstrap, and control plane.                |
|   4 | The infrastructure provider defines where machines, hosts, or nodes are located.                               |
|   5 | The bootstrap provider handles the configuration of those machines, often described as a secret.               |
|   6 | The control plane provider manages specialized logic for etcd and the Kubernetes API.                          |
|   7 | A machine represents a promise of a node and defines the host specifications.                                  |
|   8 | The machine's role is to create a reference between the machine definition and the provider ID.                |
|   9 | Once infrastructure is released, a provider ID associates the machine with the node.                           |
|  10 | Machine deployments function similarly to workload deployments, using replica sets and pods.                   |
|  11 | The control plane requires specialized logic and is built on specific machines.                                |
|  12 | Kubernetes lacks a native workflow engine, so controllers reconcile continuously to enforce sequences.         |
|  13 | The core API creates the intent, triggering infrastructure creation for necessary machines.                    |
|  14 | Only one control plane node is configured initially to establish etcd raft consensus.                          |
|  15 | Once the first control plane node is ready, bootstrap creates additional worker or control plane nodes.        |
|  16 | Contracts ensure consistency across different providers like AWS, Azure, or MetalLB.                           |
|  17 | Reading a cluster definition starts with the cluster object, then infrastructure and control plane references. |
|  18 | The bootstrap component feeds the infrastructure with the control plane configuration.                         |
|  19 | The same cluster definition can be used with different infrastructure providers like Docker, AWS, or vSphere.  |
|  20 | CAPI can be deployed using the `clusterctl init` command with a kubeconfig pointing to a cluster.              |
|  21 | Users can start building a cluster in two minutes using Docker without cloud keys.                             |
|  22 | By default, CAPI uses kubeadm, but alternative control plane providers like Kairos can be selected.            |
|  23 | Most infrastructure providers can coexist, though some bare metal setups may face DHCP conflicts.              |
|  24 | Spanning a single cluster across two providers is currently under development in the multi-cluster SIG.        |

# Video

[![Video thumbnail](https://img.youtube.com/vi/-ZdEsTwz9wE/hqdefault.jpg)](https://www.youtube.com/watch?v=-ZdEsTwz9wE)

[Watch on YouTube](https://www.youtube.com/watch?v=-ZdEsTwz9wE)
