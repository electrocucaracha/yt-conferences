---
layout: default
title: "From Traceroute to OTel Traces: Modeling Network... Antonio Jimenez Martinez, Cisco ThousandEyes"
nav_order: 230
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: Tony Jimenez from Cisco ThousandEyes presents a method to bridge the observability gap between network and application data by converting traceroute results into OpenTelemetry traces.
resource: "https://www.youtube.com/watch?v=oEcMnN9kjOY"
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

Tony Jimenez from Cisco ThousandEyes presents a method to bridge the observability gap between network and application data by converting traceroute results into OpenTelemetry traces.
The process involves collecting synthetic traceroute data, normalizing incomplete information such as non-replying hops or unreachable targets, and enriching the data with details like hostnames, ASN numbers, and geographic locations.
This enriched data is then modeled using client and server spans to represent the network path, allowing observability backends like Splunk and Grafana to visualize network topology and identify issues such as packet loss or latency spikes.
The presentation also proposes correlating network and application traces using span links to provide an end-to-end view of system performance for incident resolution.
Finally, Jimenez highlights the OpenTelemetry Network SIG’s efforts to standardize network semantic conventions, ensuring consistent data modeling across the industry.

# Main Points

|   # | Main point                                                                                                                                                                                           |
| --: | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | The session aims to bridge the observability gap by combining network and application data into a unified OpenTelemetry trace.                                                                       |
|   2 | Traceroute data is collected synthetically without instrumenting routers, then normalized, enriched, and converted into OpenTelemetry spans.                                                         |
|   3 | Normalization handles incomplete data by labeling non-replying hops as unknown and creating specific spans for unreachable targets to indicate packet loss.                                          |
|   4 | Enrichment adds context to basic traceroute data using DNS lookups for hostnames, ASN numbers, IP prefixes, and geographic locations.                                                                |
|   5 | Network paths are modeled using client and server spans for each hop, creating a hierarchical waterfall structure that visualizes the topology in observability backends.                            |
|   6 | Local and peer network attributes are defined relative to the span perspective, with local representing the source IP and peer representing the destination IP for that specific hop.                |
|   7 | Multiple traceroute attempts are combined to visualize different possible network paths and their respective probabilities or frequencies.                                                           |
|   8 | Since traceroute only provides Round Trip Time (RTT) and not start/end times, the trace completion time is used for span timestamps, while RTT is stored as a specific attribute for delay analysis. |
|   9 | Key semantic conventions include network path hop index, RTT, local and peer IP addresses, hostnames, ASN numbers, and geographic IDs.                                                               |
|  10 | Resource attributes identify the data source, including ThousandEyes test IDs, agent details, stream IDs for integration routing, and permalinks for cross-platform debugging.                       |
|  11 | Integration with observability platforms like Splunk, Grafana, and Dynatrace allows for service map visualization, aggregation views, and error filtering based on network path data.                |
|  12 | Correlating network and application data is proposed using span links to connect the final network hop to the application trace, moving beyond simple time-based matching.                           |
|  13 | Incident resolution involves comparing current network paths with historical data or other agents to identify regional issues, new hops, or increased latency.                                       |
|  14 | Proactive monitoring is enabled by identifying frequent hops and connections to predict potential widespread failures before they impact all customers.                                              |
|  15 | The OpenTelemetry Network SIG was created to standardize network telemetry semantic conventions, such as prefix and ASN naming, across the industry.                                                 |
|  16 | Client and server span kinds are used instead of creating new span kinds to maintain compatibility with existing standards, with scope names providing additional context for network paths.         |
|  17 | Traceroute-based tracing generates low-volume data compared to high-throughput application tracing, reducing the need for aggressive sampling strategies.                                            |
|  18 | ThousandEyes performs active traceroute and enrichment rather than relying solely on SNMP polling, which is used separately for device management insights.                                          |

# Video

[![Video thumbnail](https://img.youtube.com/vi/oEcMnN9kjOY/hqdefault.jpg)](https://www.youtube.com/watch?v=oEcMnN9kjOY)

[Watch on YouTube](https://www.youtube.com/watch?v=oEcMnN9kjOY)
