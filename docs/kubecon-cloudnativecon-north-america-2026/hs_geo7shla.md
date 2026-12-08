---
layout: default
title: "Binary Version Is Not Behavior: Skip-Level Kubernetes Control Plane Upgrades With... Sameer Marulkar"
nav_order: 174
parent: KubeCon + CloudNativeCon North America 2026
type: Video Note
description: 'Samir from LinkedIn’s compute infrastructure team presents a strategy to significantly accelerate Kubernetes control plane upgrades by leveraging the "emulated version" feature introduced in Kubern...'
resource: "https://www.youtube.com/watch?v=HS_gEo7shLA"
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

Samir from LinkedIn’s compute infrastructure team presents a strategy to significantly accelerate Kubernetes control plane upgrades by leveraging the "emulated version" feature introduced in Kubernetes 1.31.
Historically, upgrading from version 1.31 to 1.34 required six separate fleet rollouts, taking approximately 40 business days, because each minor version change altered API behavior and storage schemas simultaneously, preventing safe rollbacks.
By utilizing the emulated version flag, LinkedIn was able to deploy the 1.34 binary while pinning its behavior to 1.31, effectively separating the code deployment from the behavioral release.
This approach allowed them to reduce the upgrade process to a single binary rollout followed by one promotion step, cutting the total time to under seven business days and enabling safe rollbacks if issues arose.
Key takeaways include pruning removed feature gates before upgrading, verifying the emulated version via metrics rather than build info, and ensuring that deprecated APIs are cleared before promoting the emulated version to avoid breaking changes.
This method has proven effective for LinkedIn, who have since upgraded to version 1.37 using the same playbook, and offers a robust path for other organizations to manage large-scale Kubernetes upgrades with greater safety and efficiency.

# Main Points

|   # | Main point                                                                                                                                                                       |
| --: | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | LinkedIn operates over 250 Kubernetes clusters with approximately 500,000 nodes on-premises.                                                                                     |
|   2 | Traditional upgrades from Kubernetes 1.31 to 1.34 required six separate fleet rollouts, taking about 40 business days.                                                           |
|   3 | The team reduced upgrade time to under seven business days by using a single binary rollout with emulated versions.                                                              |
|   4 | Historically, swapping the Kubernetes binary changed API behavior, storage schemas, and feature gates simultaneously, preventing safe rollbacks.                                 |
|   5 | Kubernetes 1.31 introduced compatibility versions (KEP-4330), allowing the binary to run newer code while emulating older behavior.                                              |
|   6 | The emulated version flag decouples deployment from release, enabling teams to ship new binaries without changing cluster behavior immediately.                                  |
|   7 | Kubernetes 1.34 supports emulating versions up to three minors back, allowing a direct jump from 1.31 to 1.34.                                                                   |
|   8 | Validation code confirms that emulated versions only check if the target is within three minors and above the lower bound, with no memory of previous states.                    |
|   9 | Running new code under emulation still requires canary testing because emulation disables features but does not fix bugs.                                                        |
|  10 | Feature gates removed in the new binary version will prevent startup even if the emulated version is set to an older release.                                                    |
|  11 | Kubelet version skew is measured against the emulated version, meaning node upgrades must wait for the emulated version promotion.                                               |
|  12 | New feature gates added after the emulated version are unavailable during the soak period, even if present in the binary.                                                        |
|  13 | Verification should use the version info metric and Kubernetes feature enabled metric rather than relying solely on build version strings.                                       |
|  14 | The upgrade process involved three phases: pruning removed gates, rolling out the 1.34 binary with emulation pinned to 1.31, and finally promoting the emulated version to 1.34. |
|  15 | Promoting the emulated version is a reversible change, allowing teams to flip the flag back if issues arise without redeploying binaries.                                        |
|  16 | Removed APIs break during the promotion step rather than the binary swap, so deprecated API metrics must be zero before promotion.                                               |
|  17 | Alpha features are not covered by emulation and will behave according to the new binary version, requiring manual testing or disabling.                                          |
|  18 | Managed services like GKE and EKS utilize emulated versions for two-step upgrades and rollbacks, though they do not yet support three-minor jumps.                               |
|  19 | The team has successfully repeated this process to upgrade from 1.34 to 1.37, confirming the playbook's reliability.                                                             |
|  20 | Sequencing rollouts cluster-by-cluster rather than fleet-wide allowed API servers, controllers, and schedulers to be upgraded in a single wave.                                  |
|  21 | Skipping intermediate versions is safe with emulated versions because the storage schema remains compatible with the emulated version until promotion.                           |
|  22 | Teams should prune feature gates before swapping binaries to ensure the new binary can start successfully.                                                                       |
|  23 | The approach allows teams to gain security fixes and performance improvements from newer binaries without immediately adopting new behavioral changes.                           |

# Video

[![Video thumbnail](https://img.youtube.com/vi/HS_gEo7shLA/hqdefault.jpg)](https://www.youtube.com/watch?v=HS_gEo7shLA)

[Watch on YouTube](https://www.youtube.com/watch?v=HS_gEo7shLA)
