---
layout: default
title: "Breaking Things Safely, Finding Bugs Before They... Moshiur Rahman, Ericsson Software Technology"
nav_order: 357
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Moshiur Rahman, a maintainer of Metal Cube, presents a strategy for using fuzzing to discover failures in bare-metal Kubernetes components before they impact end users."
resource: "https://www.youtube.com/watch?v=KMNSq36-sDs"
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

Moshiur Rahman, a maintainer of Metal Cube, presents a strategy for using fuzzing to discover failures in bare-metal Kubernetes components before they impact end users.
He explains that while hand-authored tests cover anticipated scenarios, fuzzing systematically explores the vast space of hardware, network, and state combinations by generating mutated inputs against specific, isolated targets like parsers and validation functions.
The talk emphasizes the importance of defining clear "oracles" or invariants—such as preventing panics or ensuring valid error handling—to distinguish genuine bugs from expected behavior, ensuring that discovered issues are converted into reproducible regression tests rather than mere noise.
Rahman demonstrates a practical workflow using GitHub Actions, where short fuzzing sessions run on every pull request to provide fast feedback, while longer scheduled jobs allow for deeper exploration over time.
He highlights that this approach complements existing testing methods and offers a valuable entry point for new contributors to improve the robustness of projects like IPM, CAPM3, and the Bare Metal Operator by focusing on small, deterministic functions with well-understood expected behaviors.

# Main Points

|   # | Main point                                                                                                                                                                 |
| --: | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | Moshiur Rahman, a maintainer of Metal Cube at Exxon Software Technology, presented a talk on using fast testing to find failures before they impact end users.             |
|   2 | The core strategy involves using fuzzing to systematically explore the boundaries of Metal Cube components in a controlled and repeatable manner.                          |
|   3 | Bare metal Kubernetes environments vary widely in hardware and configuration, making it impossible to hand-author every possible input combination.                        |
|   4 | Fuzzing serves as a tool for controlled exploration to discover failures during development, allowing teams to inspect and reproduce issues before they reach production.  |
|   5 | The goal is not chaos but generating better tests by probing a large space of possible situations created by varying hardware, network, and controller states.             |
|   6 | The talk focuses on specific Metal Cube components: the IP address manager, cluster API provider, bare metal operator, and ironic standalone operator.                     |
|   7 | Fuzzing complements existing testing methods like hardware testing and code review by generating variations and turning discovered failures into reproducers.              |
|   8 | The approach requires careful boundary selection and defining correctness criteria, ensuring that fuzzing results are integrated into existing project tests.              |
|   9 | Unlike unit tests that verify specific expected behaviors, fuzzing pushes more inputs to see how a program behaves, including inputs developers did not explicitly choose. |
|  10 | An oracle is required to determine if an unusual result is a bug, such as checking for no panics, required invariants, or expected error results.                          |
|  11 | The fuzzing loop involves providing seeds, mutating inputs, exercising the oracle, observing behavior, and saving failed cases to a corpus for regression testing.         |
|  12 | Good fuzzing targets include parsers, decoders, validation paths, and small deterministic functions with clear expected behaviors and quick response times.                |
|  13 | The Metal Cube project has integrated fuzzing into GitHub Actions, running it as a one-minute test in unit tests and as a scheduled weekly job.                            |
|  14 | Current fuzzing targets include parsing BMC addresses, handling credentials, and processing root device hints in the bare metal operator.                                  |
|  15 | When a fuzzing run finds a failure, the system saves the crash input, creates an issue, and allows developers to reproduce and fix the problem locally.                    |
|  16 | The project aims to expand fuzzing coverage, with IPM currently having three targets and needing seven more for solid coverage.                                            |
|  17 | Contributors are encouraged to help by adopting fuzzing in projects like CAPM3, provided they discuss expected behaviors and invariants with maintainers.                  |
|  18 | The team prioritizes understanding expected behavior and invariants to avoid creating noise for maintainers, preferring a slow and careful adoption process.               |
|  19 | Future plans include increasing computational power and potentially using a CI fuzzing quota to support longer and more comprehensive fuzzing sessions.                    |

# Video

[![Video thumbnail](https://img.youtube.com/vi/KMNSq36-sDs/hqdefault.jpg)](https://www.youtube.com/watch?v=KMNSq36-sDs)

[Watch on YouTube](https://www.youtube.com/watch?v=KMNSq36-sDs)
