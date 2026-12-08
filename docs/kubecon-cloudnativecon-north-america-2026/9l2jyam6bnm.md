---
layout: default
title: "I Packaged My Application in a Container Image, and Now What? - Aurélie Vache, OVHcloud"
nav_order: 166
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: "Aurélie Vache, a developer advocate at OVH Cloud, presents a comprehensive guide to securing the software supply chain for a Go-based API packaged in a Docker image."
resource: "https://www.youtube.com/watch?v=9L2jYAM6BnM"
youtube_stats:
  view_count: 58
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

Aurélie Vache, a developer advocate at OVH Cloud, presents a comprehensive guide to securing the software supply chain for a Go-based API packaged in a Docker image.
She emphasizes that building an image is only the first step and outlines five critical recommendations to ensure the artifact is secure, verifiable, and compliant.
The first recommendation is generating a Software Bill of Materials (SBOM) in SPDX and CycloneDX formats to inventory dependencies and facilitate vulnerability scanning.
Next, she advises checking for known vulnerabilities using tools like Trivy and monitoring exploitability via Vulnerability Exploitability eXchange (VEX) files to distinguish between actual risks and false positives.
To guarantee integrity and origin, the fourth step involves signing the image and all associated artifacts using Cosign and Key Management Services (KMS).
Finally, she recommends generating SLSA provenance attestations to document the build process and automating these security checks within CI/CD pipelines, such as GitHub Actions, to enforce consistent security standards.

# Main Points

|   # | Main point                                                                                                                                  |
| --: | ------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | The speaker introduces a Go-based API packaged in a Docker image and discusses securing the software supply chain.                          |
|   2 | Recommendation one is to generate a Software Bill of Materials (SBOM) to inventory components, dependencies, and licenses.                  |
|   3 | SBOMs should be generated in SPDX and CycloneDX formats using tools like Trivy, Syft, or Docker Scout.                                      |
|   4 | SBOM content varies by tool, so users must select tools that accurately scan their specific image content.                                  |
|   5 | Recommendation two is to check for vulnerabilities using CVE identifiers to ensure images comply with security policies.                    |
|   6 | Scanning tools like Trivy and Grype help identify known vulnerabilities, though some results may be false positives.                        |
|   7 | Recommendation three is to monitor vulnerability exploitability using Vulnerability Exploitability eXchange (VEX) files.                    |
|   8 | VEX files indicate whether a vulnerability is exploitable in a specific application, with OpenVEX being a lightweight, cloud-native format. |
|   9 | Tools like govulncheck can automatically generate VEX files for Go applications to filter out non-exploitable CVEs.                         |
|  10 | Recommendation four is to sign container images to verify integrity and origin, protecting against registry compromise or substitution.     |
|  11 | Cosign is used to sign images, and keys should be managed via KMS with rotation for enhanced security.                                      |
|  12 | Recommendation five is to generate SLSA provenance attestations to document where, when, and how an artifact was built.                     |
|  13 | Provenance attestations can be generated during the build process using Docker Buildx with the provenance mode max parameter.               |
|  14 | Attestations provide metadata about build steps and base images, allowing users to extract the Dockerfile if needed.                        |
|  15 | Recommendation six is to automate the entire security workflow using CI/CD pipelines like GitHub Actions.                                   |
|  16 | Automation should include building, pushing, signing, generating SBOMs, creating VEX files, and verifying all artifacts.                    |
|  17 | Security best practices include avoiding high privileges in CI/CD, managing secrets securely, and pinning dependencies.                     |
|  18 | The speaker emphasizes that securing the supply chain involves protecting code, build processes, delivery, and consumption.                 |
|  19 | Attaching SBOMs, VEX files, and signatures to images creates referrers that can be discovered via OCI standards.                            |
|  20 | The speaker promotes a book on Kubernetes and Docker and invites attendees to a book signing event.                                         |

# Video

[![Video thumbnail](https://img.youtube.com/vi/9L2jYAM6BnM/hqdefault.jpg)](https://www.youtube.com/watch?v=9L2jYAM6BnM)

[Watch on YouTube](https://www.youtube.com/watch?v=9L2jYAM6BnM)
