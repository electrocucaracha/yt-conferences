---
layout: default
title: "Tracing at Scale: Running a 16 Billion Spans/Hour Pipeline... Felipe Araujo & Kaynan Coelho, Nubank"
nav_order: 194
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: Nubank’s engineering team presents their strategy for scaling distributed tracing to handle over 23 billion spans per hour and 700 terabytes of daily data with a small team of five engineers.
resource: "https://www.youtube.com/watch?v=lxXoNNwmgIc"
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

Nubank’s engineering team presents their strategy for scaling distributed tracing to handle over 23 billion spans per hour and 700 terabytes of daily data with a small team of five engineers.
To achieve this, they leveraged their "canonist" architecture by instrumenting six core shared libraries rather than thousands of individual services, ensuring consistent data collection across their mobile and backend ecosystems.
The team built a custom ingestion pipeline using OpenTelemetry collectors, S3, and SQS to implement a cost-effective micro-batching approach that balances data freshness with low infrastructure costs, avoiding the high expenses of real-time streaming.
They transitioned from basic head sampling to dynamic tail sampling using Refinery, which prioritizes slow requests, errors, and critical business paths to maximize the value of the data sent to their vendor, Honeycomb.
This infrastructure enabled significant operational improvements, including reducing mobile transaction latency from 15 seconds to 200 milliseconds by identifying bottlenecks, proactively preventing production incidents during development, and optimizing Datomic storage by eliminating redundant metadata.

# Main Points

|   # | Main point                                                                                                                                                                             |
| --: | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | Nubank scales distributed tracing to handle over 23 billion spans per hour and 700 terabytes of daily data with a team of five engineers.                                              |
|   2 | A single Pix transaction generates over 3,000 requests across 100 services, creating complex debugging challenges for errors and root causes.                                          |
|   3 | The initial approach focused on the mobile ecosystem, using a "canonical" strategy to instrument six core libraries instead of over 4,000 individual services.                         |
|   4 | This library-based instrumentation covers HTTP, Kafka, and Datomic requests, leveraging shared Clojure templates for consistency across the fleet.                                     |
|   5 | The team initially used OpenTelemetry Collector with a log aggregator for a proof of concept, validating the concept with less than 1% of Brazilian transactions.                      |
|   6 | To scale beyond the initial setup, Nubank built a custom ingestion platform requiring scalability, fault tolerance, cost-effectiveness, and data ownership.                            |
|   7 | The architecture uses a transfer application to enrich data and generate metrics before exporting to Honeycomb, ensuring resilience if the vendor fails.                               |
|   8 | Data transmission uses micro-batching via S3 and SQS to balance low latency with cost efficiency, avoiding the high expense of real-time streaming.                                    |
|   9 | Scalability is managed using Keda to auto-scale applications based on queue size, ensuring the system handles traffic variations without data loss.                                    |
|  10 | Sampling evolved from deterministic head sampling to tail sampling using Refinery to retain valuable data like errors and slow requests.                                               |
|  11 | Dynamic sampling rules prioritize slow app-side requests, 500 errors, and critical paths, reducing the volume of fast, successful business-as-usual traffic.                           |
|  12 | This shift in sampling revealed approximately 900 new services and errors that were previously missed by flat head sampling.                                                           |
|  13 | Distributed tracing identified a bottleneck where requests waited on 30 content providers, allowing teams to implement caching and reduce latency from 15 seconds to 200 milliseconds. |
|  14 | Proactive trace analysis during development helped avoid a potential large-scale incident caused by a third-party API bottleneck.                                                      |
|  15 | Analysis of Datomic audit data revealed that tracing could replace specific metadata, reducing database storage overhead by nearly 6%.                                                 |
|  16 | The team emphasizes being intentional about sampling strategies to ensure engineers receive data relevant to production problems.                                                      |
|  17 | Tail sampling decisions are coordinated across the Refinery cluster to ensure consistent sampling for all spans within a single trace.                                                 |
|  18 | Honeycomb handles the sampled data volume well, though rate limits in some countries require flow optimization.                                                                        |
|  19 | Refinery is deployed as a standalone, single-tenant cluster to maintain data ownership and avoid multi-tenant resource contention issues.                                              |
|  20 | Cost savings from micro-batching come from using cheaper AWS services like S3 and SQS compared to maintaining expensive streaming infrastructure.                                      |
|  21 | Filtering occurs at multiple stages, including within the OpenTelemetry Collector and the transfer application, to keep the collector lightweight.                                     |

# Video

[![Video thumbnail](https://img.youtube.com/vi/lxXoNNwmgIc/hqdefault.jpg)](https://www.youtube.com/watch?v=lxXoNNwmgIc)

[Watch on YouTube](https://www.youtube.com/watch?v=lxXoNNwmgIc)
