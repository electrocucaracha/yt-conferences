---
layout: default
title: "Millions of Events, One Right Order: Financial Data... Yashash Lokesh & Sri Harsha Yayi, Intuit"
nav_order: 111
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "At KubeCon, Intuit product managers Sri and Yashas presented Numa Flow, an open-source real-time data processing platform built to handle the company’s massive fintech scale, which includes process..."
resource: "https://www.youtube.com/watch?v=ZdgOe1vrn9U"
youtube_stats:
  view_count: 0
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

At KubeCon, Intuit product managers Sri and Yashas presented Numa Flow, an open-source real-time data processing platform built to handle the company’s massive fintech scale, which includes processing nearly $3 trillion in transactions across 3,000 services.
The session outlined the evolution of event processing needs from simple data enrichment to real-time analytics, machine learning inference, and event-driven AI agents, highlighting the challenges of language lock-in, uneven scaling, and strict ordering requirements inherent in financial data.
Numa Flow addresses these issues by running natively on Kubernetes, supporting polyglot development through SDKs in languages like Python, Java, and Go, and providing out-of-the-box connectors for sources like Kafka and Pulsar.
The presenters demonstrated four key use cases: simple event processing using lightweight "monovertex" sidecars, real-time analytics with flexible windowing strategies, ordered processing to ensure transactional integrity, and scalable inference pipelines that can independently allocate GPU resources and apply rate limiting for LLMs.
By enabling composable, observable, and auto-scaling pipelines, Numa Flow allows diverse teams to build reliable data workflows across various industries, from fintech to aerospace, while maintaining strict performance and reliability standards.

# Main Points

|   # | Main point                                                                                                                                                                                      |
| --: | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | Intuit operates a global fintech platform supporting products like TurboTax, QuickBooks, and Mailchimp, processing close to $3 trillion in invoices, bills, and payroll across 300+ industries. |
|   2 | The company runs approximately 3,000 services on 350+ Kubernetes clusters, emphasizing high reliability and scale for financial data processing.                                                |
|   3 | Intuit is a major open-source contributor, having donated Argo to the CNCF and winning end user awards in 2019 and 2022.                                                                        |
|   4 | Numa Flow is an open-source real-time data processing platform built at Intuit, designed to run natively on Kubernetes with auto-scaling capabilities.                                          |
|   5 | The platform supports four generations of event processing use cases: simple data enrichment, real-time analytics, ML model inference, and event-driven agents.                                 |
|   6 | A key challenge in stream processing is language lock-in, as traditional platforms are often Java-based, whereas Intuit requires support for diverse languages like Python, Go, and Rust.       |
|   7 | Numa Flow addresses uneven scaling needs by allowing independent auto-scaling for different pipeline stages, such as LLM inference which requires GPU resources and slower processing times.    |
|   8 | Reliability is critical in fintech, requiring strict idempotency, no duplicates, and robust observability to track event processing status and retries.                                         |
|   9 | Order processing is essential to ensure events like refunds are not processed before their corresponding charges, which Numa Flow enforces through hash-based partitioning.                     |
|  10 | The platform provides out-of-the-box connectors for sources like Kafka, Pulsar, and SQS, allowing developers to focus solely on business logic.                                                 |
|  11 | Numa Flow uses a concept called Monovertex for simple event processing, where components run as lightweight sidecars to ensure cost efficiency.                                                 |
|  12 | Developers can define pipelines using custom resources similar to Kubernetes deployments, specifying sources, transformers, and sinks.                                                          |
|  13 | SDKs are available in multiple languages, enabling teams to write processing logic in their preferred language while the platform handles deployment and propagation.                           |
|  14 | For analytical use cases, Numa Flow supports various windowing strategies including fixed, sliding, session, and global windows for real-time aggregation.                                      |
|  15 | Conditional forwarding allows processed data to be routed to multiple downstream sinks, such as databases, Wavefront, or other streaming systems.                                               |
|  16 | Ordered processing can be enabled per pipeline to guarantee that events for a specific key, such as an account, are processed in the exact order they occur.                                    |
|  17 | Built-in observability features provide metrics on latency, traffic, backlog, and health, facilitating easy debugging of pipeline issues.                                                       |
|  18 | For ML and agent workloads, specific vertices can be configured to run on GPU nodes while others use CPU, optimizing resource utilization.                                                      |
|  19 | Rate limiting is supported to prevent overwhelming downstream services, ensuring stable processing even when LLMs or other slow components are involved.                                        |
|  20 | Numa Flow is used in production by companies across various sectors, including fintech, telecom, IoT, aerospace, and maritime intelligence.                                                     |
|  21 | The platform supports complex polyglot pipelines where different steps, such as preprocessing and inference, can be written in different languages like Java and Python.                        |
|  22 | Auto-scaling is driven by queue depth analysis, monitoring event receipt rates, processing speeds, and downstream consumption capabilities.                                                     |
|  23 | When writing to Kafka sinks, Numa Flow uses consistent hashing to map keys to specific partitions and serializes writes per key to maintain order.                                              |

# Video

[![Video thumbnail](https://img.youtube.com/vi/ZdgOe1vrn9U/hqdefault.jpg)](https://www.youtube.com/watch?v=ZdgOe1vrn9U)

[Watch on YouTube](https://www.youtube.com/watch?v=ZdgOe1vrn9U)
