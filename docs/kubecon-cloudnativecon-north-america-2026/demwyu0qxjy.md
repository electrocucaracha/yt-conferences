---
layout: default
title: "Fast and Furious: OTel Drift - Laura Luttmer, Bindplane"
nav_order: 344
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Laura Lettmer from Dynatrace presents a case study on deploying OpenTelemetry (OTel) on a small, Raspberry Pi-powered toy truck to simulate the challenges of monitoring connected vehicles and edge ..."
resource: "https://www.youtube.com/watch?v=demWyu0qxjY"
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

Laura Lettmer from Dynatrace presents a case study on deploying OpenTelemetry (OTel) on a small, Raspberry Pi-powered toy truck to simulate the challenges of monitoring connected vehicles and edge devices.
She demonstrates that while the OTel Collector is lightweight and robust, handling the sheer volume of sensor data requires pre-processing on the device to decide what telemetry is worth sending, as most raw data never leaves the edge.
The presentation highlights the collector’s ability to buffer data during network outages and flush it upon reconnection, ensuring no data loss, while also addressing the complexities of remote management via OpenAMP for devices that cannot be directly accessed.
Lettmer further discusses fleet-wide challenges, such as configuration drift, partial reloads to minimize downtime, and the need for local coordination among multiple in-car computers, emphasizing that these are critical, non-trivial problems for real-world automotive and industrial deployments.

# Main Points

|   # | Main point                                                                                                                                                                                                        |
| --: | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | Laura Lettmer from Dynatrace presented a demo using a small K-truck equipped with a Raspberry Pi, sensors, and an OpenTelemetry Collector to illustrate edge deployment challenges.                               |
|   2 | The hardware setup included a Hall monitor for wheel rotation, an accelerometer for direction, and a temperature sensor, though the latter proved unnecessary as the motor did not overheat.                      |
|   3 | The OpenTelemetry Collector consumed only 150 to 200 megabytes of memory and 1 to 2% of CPU cores on the Raspberry Pi, demonstrating its lightweight footprint.                                                   |
|   4 | A Python script acted as a batching mechanism, reading sensors every 10 seconds to manage data volume before sending it to the collector, effectively replacing the deprecated batch processor.                   |
|   5 | Data selection is critical on edge devices; for example, impact events are captured as peak values per window to ensure critical crash data is not missed between periodic speed readings.                        |
|   6 | Counters are used for cumulative metrics like donuts and odometer readings, where the script aggregates sensor data into discrete counts before transmission.                                                     |
|   7 | Traces were implemented by treating each 10-second collection cycle as a trace, with individual spans representing the duration of each specific sensor read.                                                     |
|   8 | The collector handles network outages by queuing data on the local disk, allowing it to buffer telemetry during disconnections and flush the backlog once connectivity is restored.                               |
|   9 | During a simulated five-minute outage, the collector’s queue filled up, and upon reconnection, it sent over 4,000 items in the first minute compared to the normal rate of 1,200 per minute.                      |
|  10 | The queue size must be carefully sized to fit available disk space, as exceeding it results in data drops, which is a significant consideration for real vehicles with limited storage.                           |
|  11 | The OTel Industrial Group is developing standard receivers for industrial protocols and factory equipment, addressing the need for proper collector integration beyond custom scripts.                            |
|  12 | Remote management is achieved via an OpenAMP connection where the device initiates the link to the console, allowing for configuration pushes and health status reporting without inbound ports.                  |
|  13 | The OTel Supervisor process ensures the collector remains running by restarting it if it crashes and maintaining the management connection, which is essential for unattended fleet devices.                      |
|  14 | Configuration changes currently require a full collector restart, causing brief data gaps; partial reload capabilities are being developed to update only changed components without disrupting active pipelines. |
|  15 | Fleet management faces config drift challenges because vehicles come online at unpredictable times, requiring the management console to track which configuration version each device is running.                 |
|  16 | In multi-computer vehicle architectures, a central management node holds configuration copies and distributes them to local collectors via local sockets, avoiding the need for open network ports.               |
|  17 | The central node must buffer configuration changes until all local collectors are ready to receive them, ensuring consistency even when some systems are still booting or offline.                                |
|  18 | Key takeaways include the necessity of on-device data filtering, the importance of robust queuing for offline periods, and the unique constraints of managing devices that cannot be directly reached.            |

# Video

[![Video thumbnail](https://img.youtube.com/vi/demWyu0qxjY/hqdefault.jpg)](https://www.youtube.com/watch?v=demWyu0qxjY)

[Watch on YouTube](https://www.youtube.com/watch?v=demWyu0qxjY)
