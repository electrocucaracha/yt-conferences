---
layout: default
title: "Achieving Cross-Cloud Portability with... Michael M., Daniel B., Sitesh P., Bridget K. & Jesse B."
nav_order: 136
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "This presentation by the Kubernetes SIG Cloud Provider team introduces Koro, a resource orchestrator designed to achieve cross-cloud portability and simplify infrastructure management."
resource: "https://www.youtube.com/watch?v=GP8mYv_5Plc"
youtube_stats:
  view_count: 59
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

This presentation by the Kubernetes SIG Cloud Provider team introduces Koro, a resource orchestrator designed to achieve cross-cloud portability and simplify infrastructure management.
The speakers explain that Koro addresses the complexity of managing cloud resources by providing a vendor-neutral abstraction layer that unifies disparate tools like Terraform and custom controllers into a single declarative system.
A key feature highlighted is the Resource Graph Definition (RGD), which allows platform teams to define complex infrastructure dependencies and health conditions using simple YAML, thereby abstracting cloud-specific details from product teams.
In a live demonstration, the team showed how a nine-line YAML configuration could deploy a GenAI sentiment analysis service across GCP, Azure, and AWS simultaneously, with Koro automatically handling resource ordering, reconciliation, and status reporting.
The session concluded by emphasizing Koro’s ability to provide continuous reconciliation, detailed observability through Prometheus metrics, and a streamlined developer experience that reduces the need for custom Go controllers while ensuring consistent, auditable deployments across multiple cloud environments.

# Main Points

|   # | Main point                                                                                                                                                                                                                |
| --: | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | The presentation introduces the Kubernetes SIG Cloud Provider and its subproject, Koro, which aims to achieve cross-cloud portability for resource orchestration.                                                         |
|   2 | Koro addresses the complexity of managing cloud-native workloads that require external resources like storage, load balancers, and caching, which often leads to fragmented tooling and multiple sources of truth.        |
|   3 | The project promotes a "Kubernetes in, Kubernetes out" philosophy, ensuring that all infrastructure components are managed within the cluster using standard APIs rather than external tools like Terraform.              |
|   4 | Koro utilizes Resource Graph Definitions (RGDs) to allow platform teams to define complex infrastructure compositions using CEL expressions without writing Go controllers or custom operators.                           |
|   5 | A key feature is the abstraction of cloud-specific details, such as storage classes and compliance requirements, into config maps, allowing product teams to deploy services with minimal configuration.                  |
|   6 | The system enforces vendor neutrality by supporting various underlying resource providers, including Crossplane, ACK, KCC, and ASO, while maintaining a consistent user experience across different cloud environments.   |
|   7 | Koro implements a continuous reconciliation loop that constantly compares the desired state defined in RGDs with the actual state of the infrastructure, automatically correcting drift and recreating deleted resources. |
|   8 | Status conditions are used to provide observability into the health of the composed resources, allowing platform teams to define specific health metrics like "ready" or "model cache bound" for applications.            |
|   9 | The platform can emit Prometheus-based duration metrics to track how long resources remain in specific states, enabling better alerting and integration with existing observability systems like Datadog or CloudWatch.   |
|  10 | A demonstrated use case involves deploying a GenAI sentiment analysis service to GCP, Azure, and AWS using only nine lines of YAML, showcasing the simplicity of the user-facing API.                                     |
|  11 | The separation of concerns allows product teams to focus on application parameters like replicas and models, while platform teams manage the underlying infrastructure logic and cloud-specific anomalies.                |
|  12 | Koro handles dependency ordering automatically by creating a topologically sorted graph, ensuring that resources like certificates are created before load balancers without manual scripting.                            |
|  13 | The project supports conditional logic in RGDs, enabling features like optional monitoring or GPU-specific configurations to be included or excluded based on user input.                                                 |
|  14 | The presentation concludes by emphasizing that Koro allows organizations to ship consistent platform APIs, reducing the need for specialist teams and manual ticketing between infrastructure and workload teams.         |

# Video

[![Video thumbnail](https://img.youtube.com/vi/GP8mYv_5Plc/hqdefault.jpg)](https://www.youtube.com/watch?v=GP8mYv_5Plc)

[Watch on YouTube](https://www.youtube.com/watch?v=GP8mYv_5Plc)
