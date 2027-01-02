---
title: Installation and Usage
description: How to install, connect and run Falco Talon
weight: 4
---

Falco Talon is deployed next to Falco, in the cluster it protects, and receives its events over HTTP.

| Page | Use it when |
| --- | --- |
| [Installation in k8s with Helm](/docs/installation_usage/helm/) | you deploy in Kubernetes, on its own or as a Falco sub-chart |
| [Installation from the sources](/docs/installation_usage/sources/) | you develop on Falco Talon, or run it outside a cluster |
| [Connect Falcosidekick to Falco Talon](/docs/installation_usage/falcosidekick/) | your events already go through Falcosidekick |
| [Usage](/docs/installation_usage/usage/) | you want the CLI: checking rules, listing actionners |
| [Metrics](/docs/installation_usage/metrics/) | you collect Prometheus or OTEL metrics |
| [Traces](/docs/installation_usage/traces/) | you collect OTEL traces |

If you are starting from scratch, the [getting started](/docs/getting-started/) page installs Falco and Falco Talon together and triggers a first response.
