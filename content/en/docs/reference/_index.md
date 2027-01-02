---
title: Reference
description: HTTP endpoints, event payload and priorities
weight: 9
---

## HTTP endpoints

Falco Talon serves everything on a single address, `listen_address:listen_port` (`0.0.0.0:2803` by default).

| Endpoint | Method | Purpose |
| --- | --- | --- |
| `/` | `POST` | Receives a Falco event as a JSON payload |
| `/healthz` | `GET` | Health probe, answers `{"status": "ok"}` |
| `/metrics` | `GET` | Prometheus metrics, see [Metrics](/docs/installation_usage/metrics/) |

Any method other than `POST` on `/`, or a body that is not a valid event, is answered with a `400`.

If the request carries W3C trace context headers, they are picked up and the event is attached to the incoming trace. See [Traces](/docs/installation_usage/traces/).

## Event payload

The payload is the JSON that Falco produces with its `http_output`, which Falcosidekick forwards unchanged:

```json
{
  "output": "A shell was spawned in a container with an attached terminal",
  "priority": "Notice",
  "rule": "Terminal shell in container",
  "time": "2027-01-02T10:12:41.123456789Z",
  "source": "syscall",
  "hostname": "node-1",
  "output_fields": {
    "k8s.ns.name": "default",
    "k8s.pod.name": "demo",
    "proc.cmdline": "sh",
    "user.name": "root"
  },
  "tags": ["container", "shell", "mitre_execution"]
}
```

| Field | Used for |
| --- | --- |
| `rule` | matched against `match.rules` |
| `priority` | matched against `match.priority` |
| `source` | matched against `match.source`; defaults to `syscall` when absent |
| `tags` | matched against `match.tags` |
| `output_fields` | matched against `match.output_fields`, and used by the actionners to find the object to act on |
| `output` | the human-readable message, reported by the notifiers |
| `hostname` | the node where the event occurred |
| `time` | the time of the event |

The `output_fields` are also what the [required fields](/docs/actionners/list/) of an actionner refer to: `kubernetes:terminate` needs `k8s.pod.name` and `k8s.ns.name` to know which pod to terminate.

Falco Talon adds two things of its own: a `trace_id`, which ties the event to every action it triggers in the logs and the traces, and a `context` section, described in [Contexts](/docs/actionners/contexts/).

## Priorities

Priorities are ordered, which is what makes `>=Critical` meaningful. From the lowest to the highest:

`Debug` < `Informational` < `Notice` < `Warning` < `Error` < `Critical` < `Alert` < `Emergency`

The comparison is case-insensitive, but the spelling must be exact: `Informational` is recognised, `Info` is not. An unrecognised priority ranks below `Debug`, so it never satisfies a `>=` comparison.

## CLI

The binary is both the server and a small toolbox to check and inspect your rules. See [Usage](/docs/installation_usage/usage/) for the full list of commands.

```shell
falco-talon server -c config.yaml -r rules.yaml
falco-talon rules check -r rules.yaml -r rules_override.yaml
falco-talon rules print -r rules.yaml
falco-talon actionners list
falco-talon notifiers list
falco-talon outputs list
```
