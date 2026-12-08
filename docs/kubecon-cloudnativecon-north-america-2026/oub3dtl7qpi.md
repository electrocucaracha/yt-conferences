---
layout: default
title: "Exploring Telemetry Quality - Jacob Aronoff, Tero"
nav_order: 381
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Jacob Aranoff, a Senior Staff Engineer at Kribl, presents a session on the critical importance of telemetry quality, highlighting how noise, poor attribution, and PII leaks degrade incident respons..."
resource: "https://www.youtube.com/watch?v=OUB3dTl7QPI"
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

Jacob Aranoff, a Senior Staff Engineer at Kribl, presents a session on the critical importance of telemetry quality, highlighting how noise, poor attribution, and PII leaks degrade incident response and system reliability.
He illustrates these challenges with a real-world incident where bad telemetry overwhelmed collectors and obscured root causes due to inconsistent service naming across different observability tools.
To address these issues, the talk emphasizes OpenTelemetry semantic conventions as a shared vocabulary for standardizing data types, units, and meanings, which is essential for effective correlation, vendor migration, and AI-driven analysis.
The presentation introduces Weaver, a tool that treats semantic conventions as an API to enable organizations to define and validate custom standards, and discusses the development of "policies," a new intent-based framework designed to enforce these standards dynamically within pipelines.
These policies aim to solve performance bottlenecks and governance challenges by using efficient matching techniques like Hyperscan to filter, redact, and sample data in real-time, ensuring that telemetry remains useful, cost-effective, and compliant across diverse infrastructure environments.

# Main Points

|   # | Main point                                                                                                                                                                      |
| --: | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | Telemetry quality is critical because noise degrades signal, poor attribution hinders cross-service correlation, and PII leakage poses significant security risks.              |
|   2 | An incident example showed how bad telemetry caused a stampede of retries and stack traces, overwhelming OpenTelemetry collectors and leading to data loss and useless queries. |
|   3 | Inconsistent service naming across different emitters like Prometheus, Jaeger, and Fluent Bit makes joining data difficult and requires complex regexes for correlation.        |
|   4 | OpenTelemetry semantic conventions provide a shared vocabulary for naming, types, units, and meaning across traces, metrics, logs, and profiles to ensure consistency.          |
|   5 | Semantic conventions include requirement levels such as required, recommended, and optional, which help standardize data expectations across different languages and vendors.   |
|   6 | Strong standards facilitate vendor migrations by allowing dashboards and alerts to be ported more easily without rewriting logic for different naming conventions.              |
|   7 | Weaver is a tool that treats semantic conventions as an API, enabling organizations to define custom schemas, validate telemetry, and generate types and documentation.         |
|   8 | Weaver supports live checking of telemetry to verify that emitted data adheres to defined conventions, helping catch issues before they reach production.                       |
|   9 | Common gaps in the ecosystem include a lack of automated tooling, insufficient guardrails against cardinality bursts, and challenges with automatic instrumentation at scale.   |
|  10 | Performance issues arise when running thousands of filtering rules in systems like Vector or the Collector, causing significant latency or crashes.                             |
|  11 | Governance is difficult to manage when rules must be written in multiple languages like OTTL, VRL, and Lua, leading to maintenance burdens and inconsistent enforcement.        |
|  12 | OpenTelemetry policies are intent-based, portable actions that can be implemented across different systems to enforce semantic conventions and data quality standards.          |
|  13 | Policies are designed to be performant, dynamic, self-contained, idempotent, fail-open, and deterministic to ensure reliability and ease of testing.                            |
|  14 | Hyperscan is used to compile policies into a regular expression database, enabling high-performance concurrent matching that outperforms standard OTTL or VRL implementations.  |
|  15 | Adoption of policies includes merged OTTL support, sample libraries in Go, Rust, and Zig, and ongoing work to integrate them into SDKs and collectors.                          |
|  16 | Desired policy capabilities include better sampling to reduce volume while preserving context, and metric deaggregation to remove high-cardinality attributes early.            |
|  17 | Policies aim to solve governance issues by allowing different stakeholders to define rules for cost, PII, and data retention without complex YAML merging.                      |
|  18 | The initial feature set for policies focuses on filtering, adding attributes, renaming, and reporting errors, with removal of data being more complex.                          |
|  19 | Vendor-agnostic dashboard tools like Perses exist, but standardizing alerts and monitors across vendors remains an open challenge in the ecosystem.                             |

# Video

[![Video thumbnail](https://img.youtube.com/vi/OUB3dTl7QPI/hqdefault.jpg)](https://www.youtube.com/watch?v=OUB3dTl7QPI)

[Watch on YouTube](https://www.youtube.com/watch?v=OUB3dTl7QPI)
