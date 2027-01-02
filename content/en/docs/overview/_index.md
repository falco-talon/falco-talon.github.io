---
title: Overview
description: What is Falco Talon?
weight: 1
---

{{% alert title="Project status" color="warning" %}}
Falco Talon is an [incubating](https://github.com/falcosecurity/evolution/blob/main/REPOSITORIES.md#incubating) project of the Falco ecosystem. The rule syntax and the actionner parameters may still change between minor releases, so pin a version and read the [release notes](https://github.com/falcosecurity/falco-talon/releases) before upgrading.
{{% /alert %}}

## What is Falco Talon?

`Falco Talon` is a **response engine** for Kubernetes. [`Falco`](https://falco.org) detects suspicious behaviour at runtime and emits an `event`; Falco Talon receives that event, decides whether it matches one of your rules, and runs the actions you declared, in order, within milliseconds.

It is the missing half of runtime security: Falco tells you that a shell was opened inside a container, Falco Talon is what terminates that pod, labels it for forensics, collects its logs to an S3 bucket and reports the result to Slack, without you writing a single line of code.

{{< diagram src="architecture.svg" caption="Falco detects, Falco Talon responds: the event is matched against your rules, the actions run, the artifacts and results are shipped out." >}}

## Why we created Falco Talon

Over the years, the Falco community proposed several ways to react to Falco events. They all relied on a third-party FaaS (Function as a Service) platform, and they all shared the same drawbacks:

* every action had to be written by the user, who then owned the error handling, the Falco event format, the authentication, the complexity of the Kubernetes SDK, the security of the function and the upgrades of its dependencies;
* the cold start of the function added latency to a response that should be immediate;
* chaining several actions in sequence was difficult;
* the function and its configuration were tightly coupled, so changing a parameter meant redeploying code.

Falco Talon is a purpose-built alternative: the actions ship with the binary, and you only describe *when* to run them.

| | FaaS-based response | Falco Talon |
| --- | --- | --- |
| Writing an action | You write and maintain the code | Pick a built-in actionner |
| Reaction time | Function cold start, then run | In-process, milliseconds |
| Chaining actions | Orchestrated by you | A list of actions in the rule |
| Changing a parameter | Redeploy the function | Edit a YAML file, hot reloaded |
| Kubernetes permissions | Per function | One ServiceAccount, documented per actionner |

## What it gives you

* **No code.** Rules are YAML, in the same spirit as Falco's own rules, with the same append and override mechanisms.
* **Built-in actionners.** Terminate, label, annotate, cordon, drain, exec, capture a tcpdump, collect logs, apply a network policy, invoke a Lambda, and more. See the [full list](/docs/actionners/list/).
* **Sequential actions.** A rule runs its actions in order, and each action decides whether the next one should still run.
* **Fine-grained matching.** Match on the Falco rule name, the priority, the tags or the output fields of the event.
* **Context injection.** Enrich the event with data from Kubernetes or the cloud provider before acting, so an action can be parameterised by the node, the region or the instance profile it concerns.
* **Artifacts where you want them.** Logs, captures and downloaded files can be stored in S3, GCS, MinIO or on a local volume.
* **Notifications.** Report what was done to Slack, SMTP, Loki, Elasticsearch, Kubernetes events or any webhook.
* **Observability.** Structured logs carrying a trace ID, Prometheus metrics, and OpenTelemetry metrics and traces.
* **Deployment.** An official Helm chart, and a deduplication mechanism that survives running several replicas.

## Matching an event

A rule can match on any combination of:

| Criterion | Operators | Example |
| --- | --- | --- |
| Falco rule name | `=` | `Terminal shell in container` |
| Priority | `=`, `>`, `>=`, `<`, `<=` | `>=Critical` |
| Tags | `=` | `container, shell, mitre_execution` |
| Output fields | `=`, `!=` | `k8s.ns.name!=kube-system` |
| Source | `=` | `syscall` |

## What it is good for

* Reacting in real time to Falco events, in the cluster where they happen.
* Applying a precise response to a precise event, rather than one generic webhook for everything.
* Overriding the response of a default Falco rule for a specific namespace, workload or tag.

## What it is not good for

* Workflows with conditional branching between steps: actions run in sequence, and an action can stop the sequence, but it cannot choose between two different branches.
* Reacting to anything other than Falco events: Falco Talon is not a general-purpose automation engine.

## Where should I go next?

* [Getting started](/docs/getting-started/): run Falco Talon and trigger your first response in a few minutes.
* [Concepts](/docs/concepts/): the vocabulary, the architecture and how an event is processed.
* [Rules](/docs/rules/): the syntax that maps events to actions.
