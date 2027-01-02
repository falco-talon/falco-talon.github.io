---
title: Documentation
linkTitle: Docs
menu: {main: {weight: 20}}
weight: 20
description: Everything needed to run Falco Talon and write your own responses
---

Falco Talon turns a [Falco](https://falco.org) detection into an action on your cluster. These pages cover what it is, how to run it, and how to describe the response you want.

## Start here

| | |
| --- | --- |
| [Overview](/docs/overview/) | What Falco Talon is, why it exists, and what it is not good for |
| [Getting started](/docs/getting-started/) | From an empty cluster to a first automated response |
| [Concepts](/docs/concepts/) | The vocabulary and the path an event takes through the engine |

## Run it

| | |
| --- | --- |
| [Installation and usage](/docs/installation_usage/) | Helm, sources, Falcosidekick, CLI, metrics and traces |
| [Configuration](/docs/configuration/) | Every static setting and its environment variable |

## Write your responses

| | |
| --- | --- |
| [Rules](/docs/rules/) | The syntax mapping events to actions |
| [Actionners](/docs/actionners/) · [list](/docs/actionners/list/) | The 17 built-in actions, their parameters and the permissions they need |
| [Notifiers](/docs/notifiers/) · [list](/docs/notifiers/list/) | Where to report what was done |
| [Outputs](/docs/outputs/) · [list](/docs/outputs/list/) | Where to store the artifacts an action produces |
| [Reference](/docs/reference/) | HTTP endpoints, event payload and priorities |

{{% alert title="Info" color="info" %}}
This documentation describes the [latest release](https://github.com/falcosecurity/falco-talon/releases) of Falco Talon. Features merged but not released yet are not covered here.
{{% /alert %}}
