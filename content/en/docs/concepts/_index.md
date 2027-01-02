---
title: Concepts
weight: 2
description: Understand the concepts of Falco Talon
---

## Architecture

`Falco Talon` receives its `events` from [`Falco`](https://falco.org) directly, or through [`Falcosidekick`](https://github.com/falcosecurity/falcosidekick) when you already fan your events out to several destinations:

{{< diagram src="event-sources.svg" caption="Falco can post its events to Falco Talon directly, or through Falcosidekick when they are already fanned out." >}}

Both are plain HTTP: Falco Talon exposes an endpoint, and whoever sends the event `POST`s a JSON payload to it. See [Sources](/docs/installation_usage/sources/) for how to configure each of them.

## How an event is processed

Once an event reaches Falco Talon, it always goes through the same pipeline:

{{< diagram src="event-pipeline.svg" caption="Every event goes through the same five steps." >}}

1. **Decode.** The JSON payload sent by Falco is parsed into an event.
2. **Deduplicate.** Events repeating the same origin action are discarded, see [Deduplication](#deduplication) below.
3. **Match.** The rules are evaluated from top to bottom. Every rule that matches triggers its actions, unless one of them sets `continue: false`, which stops the evaluation of the remaining rules.
4. **Act.** The actions of the rule run in sequence. Each action calls an actionner, optionally enriched with a context, and can stop the sequence.
5. **Store and notify.** Artifacts produced by an action are sent to its output, and the result of the action is sent to the notifiers.

## Keywords

### Event

A possible threat or suspicious action detected by `Falco` and forwarded to its outputs.

For example:

* [BPF Program Not Profiled](https://thomas.labarussias.fr/falco-rules-explorer/?source=syscalls&hash=1f6f21e3cf389d5b1970006c3acc1a92)
* [Service Account Created in Kube Namespace](https://thomas.labarussias.fr/falco-rules-explorer/?source=k8s_audit&hash=b5a8cad895c664de9e626483fe9bbc91)
* [Exfiltrating Artifacts via Kubernetes Control Plane](https://thomas.labarussias.fr/falco-rules-explorer/?source=syscalls&hash=895b0567a065496ab1c5e877c9afc8c7)

### Rule

A rule defines the criteria that link events to the actions to run.

See [Rules](/docs/rules/) to know more.

### Action

Each rule runs its actions in sequence; each action refers to an actionner, which does the work.

See [Action](/docs/rules/#action) to know more.

### Actionner

An actionner defines what an action actually does. Actionners are named `category:action`, where the category groups those sharing a client, such as the Kubernetes API or an AWS session.

For example:

* [kubernetes:terminate](/docs/actionners/list/#kubernetesterminate)
* [kubernetes:networkpolicy](/docs/actionners/list/#kubernetesnetworkpolicy)
* [kubernetes:script](/docs/actionners/list/#kubernetesscript)

See [Actionners](/docs/actionners/) to know more.

### Notifier

A notifier defines where to report the result of an action: Slack, SMTP, Loki, Elasticsearch, a Kubernetes event or any webhook.

See [Notifiers](/docs/notifiers/) to know more.

### Output

Some `actionners` allow or require an `output`: the target where the resulting artifact is stored. For example, `kubernetes:log` only allows an output to store the collected logs, and prints them inside the log line when none is set, whereas `kubernetes:download` requires one to store the file downloaded from the pod.

See [Outputs](/docs/outputs/) to know more.

### Context

The `context` is made of elements taken from the original `Falco` event, from `Falco Talon` itself and from other sources, and can be used to configure the `actions` dynamically. Some `actionners` also accept extra sources of information, such as the cloud provider or the Kubernetes node.

See [Contexts](/docs/actionners/contexts/) to know more.

### Deduplication

`Falco Talon` deduplicates the events it receives. `Falco` may trigger the same rule several times for a single origin action, for example because the thread ID changed, and deduplication avoids running the same action over and over.

It also works when several replicas of `Falco Talon` run in the same cluster: a [lease](https://kubernetes.io/docs/concepts/architecture/leases/) is used to elect a leader that aggregates the events coming from all the other replicas. If the leader disappears, a new one is elected automatically.

{{< diagram src="deduplication.svg" caption="With several replicas, a lease elects the leader that aggregates and deduplicates the events." >}}

See [Configuration](/docs/configuration/) for the related settings.
