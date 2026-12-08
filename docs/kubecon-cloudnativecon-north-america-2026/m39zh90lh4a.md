---
layout: default
title: "Introducing go-yaml's New Plugin System - Ingy döt Net, YAML LLC"
nav_order: 119
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "In this presentation, Ingy döt Net, the inventor of YAML, introduces the new plugin system in Go YAML v4, designed to address long-standing limitations in the language’s flexibility and compatibility."
resource: "https://www.youtube.com/watch?v=M39Zh90Lh4A"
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

In this presentation, Ingy döt Net, the inventor of YAML, introduces the new plugin system in Go YAML v4, designed to address long-standing limitations in the language’s flexibility and compatibility.
He demonstrates how plugins like the alias data and function tag modules allow users to import external variables, create custom DSLs, and extend YAML behavior without breaking existing standards.
The talk also highlights the release of YAML Script, a fully programmable language that compiles to native binaries or Go code, and YAML Star, a universal loader aiming for 100% spec compatibility across 32 languages.
Additionally, döt Net discusses the consolidation of the Go YAML project under the YAML organization, including the integration of Kubernetes forks, and outlines future plans to update the YAML specification based on experimental features tested through these new tools.

# Main Points

|   # | Main point                                                                                                                                                                    |
| --: | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | The speaker introduced the new plugin system in Go YAML v4, which allows users to modify YAML behavior without changing the core specification.                               |
|   2 | A new alias data plugin enables importing variables from separate YAML files and using them as anchors, solving the limitation that anchors cannot span multiple documents.   |
|   3 | A function tag plugin allows custom tags to trigger internal functions, such as loading external files, creating a custom YAML DSL.                                           |
|   4 | The speaker explained the internal YAML processing pipeline, which includes scanning, parsing, composing, resolving implicit tags, and constructing the final data structure. |
|   5 | Go YAML v4 includes a new command-line tool that can display internal tokens, events, and node structures to help users debug YAML issues.                                    |
|   6 | The speaker, Ingy döt Net, is the original inventor of YAML and has taken over maintenance of the Go YAML project after the original author archived it.                      |
|   7 | The Go YAML project was integrated into Kubernetes, and the speaker collaborated with community members to manage the transition and development.                             |
|   8 | Go YAML v4.0.0 was released after 18 months of development, with a focus on stability and a new API that preserves backward compatibility for v2 and v3.                      |
|   9 | The plugin system allows for experimental features, such as tab indentation, to be tested and potentially adopted into future YAML specifications.                            |
|  10 | YAML Script is a programming language that is 100% YAML, capable of compiling to native binaries, WebAssembly, and Go code.                                                   |
|  11 | YAML Schema is a new schema language designed to be more readable and easier to use than JSON Schema, with tools to convert between the two formats.                          |
|  12 | YAML Star is a general-purpose YAML loader that shares the same plugin system as Go YAML, aiming to provide a 100% compatible YAML library across multiple languages.         |
|  13 | The speaker demonstrated that YAML Script can be used to write complex applications, such as a Figlet implementation, and can even generate the presentation slides.          |
|  14 | Plugins can be written in YAML Script, allowing for dynamic customization of YAML parsing and processing, including custom parsers for formats like CSV.                      |
|  15 | The speaker emphasized the goal of creating a unified YAML ecosystem where the specification can be updated and implemented consistently across all languages.                |
|  16 | The new load and dump API in Go YAML v4 supports options for plugins, allowing for customization of both input parsing and output formatting.                                 |
|  17 | The speaker plans to develop plugins for handling comments and custom output layouts, addressing common pain points in YAML usage.                                            |
|  18 | The plugin architecture is designed to be extensible, allowing users to create their own plugins and replace default behaviors as needed.                                     |
|  19 | The speaker highlighted the importance of community feedback and collaboration in shaping the future of YAML and its implementations.                                         |
|  20 | The talk concluded with a Q&A session where the speaker addressed questions about output control, plugin availability, and the relationship between Go YAML and YAML Star.    |

# Video

[![Video thumbnail](https://img.youtube.com/vi/M39Zh90Lh4A/hqdefault.jpg)](https://www.youtube.com/watch?v=M39Zh90Lh4A)

[Watch on YouTube](https://www.youtube.com/watch?v=M39Zh90Lh4A)
