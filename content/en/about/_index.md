---
title: About Falco Talon
linkTitle: About
description: Where Falco Talon comes from, and where it sits in the Falco ecosystem
---

{{% blocks/cover title="About Falco Talon" image_anchor="bottom" height="auto" %}}

A response engine built for Falco, by the Falco community.
{.mt-4}

{{% /blocks/cover %}}

{{% blocks/section color="white" %}}

<div class="col-12 col-lg-9 mx-auto">

## Why the project exists

Falco has been detecting threats at runtime for years, and the question that always followed a detection was the same: *and then what?*

The answers the community came up with all relied on a third-party FaaS platform. Each one meant writing a function, keeping it up to date with the Falco event format, granting it access to the Kubernetes API, and paying a cold start before anything happened. The response, the part that has to be immediate, ended up being the slowest and the most fragile piece of the chain.

Falco Talon takes the opposite approach. The actions are built into the binary, the mapping between an event and the actions is declarative YAML, and the whole thing runs next to Falco in the same cluster.

## Where it sits

Falco Talon is an [incubating](https://github.com/falcosecurity/evolution/blob/main/REPOSITORIES.md#incubating) project of the [Falco](https://falco.org) ecosystem, hosted under the [falcosecurity](https://github.com/falcosecurity) organisation. Falco itself is a CNCF graduated project.

It is designed to work with [Falco](https://falco.org) and, optionally, [Falcosidekick](https://github.com/falcosecurity/falcosidekick), and it is shipped as a sub-chart of the official Falco Helm chart.

## People and licence

Falco Talon was created by [Thomas Labarussias](https://github.com/Issif) and is maintained by the Falco community. The current maintainers are listed in the [OWNERS](https://github.com/falcosecurity/falco-talon/blob/main/OWNERS) file of the repository.

The project is licensed under the [Apache 2.0](https://github.com/falcosecurity/falco-talon/blob/main/LICENSE) licence.

The Falco logo used on this site comes from the [Falco brand assets](https://github.com/falcosecurity/falco/tree/master/brand) and is Apache 2.0 licensed. Falco and its brand are governed by the [Cloud Native Computing Foundation](https://www.linuxfoundation.org/legal/trademark-usage).

## Taking part

Issues, pull requests and questions are all welcome, see the [contribution guidelines](/docs/contribution-guidelines/). The fastest way to reach the maintainers is the `#falco` channel on the [Kubernetes Slack](https://kubernetes.slack.com/messages/falco).

</div>

{{% /blocks/section %}}
