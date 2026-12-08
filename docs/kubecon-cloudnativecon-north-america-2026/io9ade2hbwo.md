---
layout: default
title: "Your CI's Mistaken Identity - Andrew McNamara, Red Hat & Maia Iyer, IBM"
nav_order: 57
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Andrew McNamara and Maya present a solution to the security risks inherent in CI/CD pipelines, where tasks often share broad permissions via common service accounts, creating significant attack vec..."
resource: "https://www.youtube.com/watch?v=io9AdE2hbwo"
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

Andrew McNamara and Maya present a solution to the security risks inherent in CI/CD pipelines, where tasks often share broad permissions via common service accounts, creating significant attack vectors if a single pod is compromised.
They introduce workload identity using the SPIFFE standard and its implementation, SPIRE, to assign granular, unique identities to individual tasks rather than relying solely on namespace and service account defaults.
By combining SPIRE with Kyverno admission control policies, they demonstrate how to enforce strict trust levels, ensuring that only tasks from trusted, digest-pinned, and signed OCI registries receive privileged "prod" identities, while untrusted or inline tasks are restricted to lower-privilege "dev" roles.
This approach enables zero-trust practices by allowing systems like Zot registries and Vault to authorize access based on specific SPIFFE IDs, eliminating the need for static credentials and securing legacy integrations.
The speakers conclude that shifting verification to admission time prevents malicious tasks from executing, providing a robust, deployable framework for enhancing CI/CD security using existing open-source tools.

# Main Points

|   # | Main point                                                                                                                                                                                |
| --: | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | Mistaken identities are common in CI/CD pipelines where multiple pods share the same namespace and service account, creating security risks if one pod is compromised.                    |
|   2 | Workload identity functions like a passport, using a trusted SPIFFE authority to perform out-of-band checks and issue SVIDs containing specific SPIFFE IDs.                               |
|   3 | SPIRE, a CNCF project implementing SPIFFE, defaults to using namespace and service account for identity, but can be configured to attest to more granular attributes for better security. |
|   4 | In Tekton, pipeline runs typically share a single service account by default, allowing compromised tasks to access sensitive operations like pushing to registries or retrieving secrets. |
|   5 | Attack vectors include rogue task runs or malicious tasks added to a pipeline that leverage shared identities to perform unauthorized actions.                                            |
|   6 | Tekton resolvers allow tasks to be stored in OCI registries, providing immutability through digests and enabling verification via Sigstore signatures and attestations.                   |
|   7 | Kyverno policies can be used to enforce identity separation by defaulting tasks to a 'dev' role and elevating them to a 'prod' role only if specific trust criteria are met.              |
|   8 | Trust criteria for elevated identities include using digest-pinned bundle resolvers, sourcing from trusted registries, and possessing valid signatures from trusted keys.                 |
|   9 | Admission control policies ensure that only the Tekton controller can create pods with trusted labels, preventing attackers from forging identities or bypassing verification.            |
|  10 | The 'mailbox pattern' allows legacy systems requiring static credentials to access them securely via Vault, which validates the requesting workload's SPIFFE ID before releasing secrets. |
|  11 | Native OIDC providers like the Zot registry can authorize access based on valid JWTs or X.509 certificates with specific SPIFFE IDs, eliminating the need for static credentials.         |
|  12 | Sigstore identities can be scoped to individual tasks, allowing specific tasks to sign artifacts or generate attestations that can be verified against expected task identities.          |
|  13 | To mitigate cache poisoning risks, the solution avoids Persistent Volume Claims (PVCs) by encapsulating local work directories into OCI registry artifacts with digest references.        |
|  14 | Shifting verification to admission time prevents untrusted or malicious tasks from being scheduled, reducing the attack surface before execution begins.                                  |
|  15 | The presented solution uses existing tools like SPIRE, Kyverno, and Sigstore, demonstrating that granular workload identity and zero-trust practices are implementable today.             |

# Video

[![Video thumbnail](https://img.youtube.com/vi/io9AdE2hbwo/hqdefault.jpg)](https://www.youtube.com/watch?v=io9AdE2hbwo)

[Watch on YouTube](https://www.youtube.com/watch?v=io9AdE2hbwo)
