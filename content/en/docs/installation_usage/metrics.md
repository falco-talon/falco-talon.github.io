---
title: Metrics
description: The metrics exposed by Falco Talon, in the Prometheus and OTEL formats
weight: 5
---

Falco Talon counts what it receives and what it does. The same five counters are exposed in the Prometheus format and, optionally, pushed to an OpenTelemetry collector.

## The counters

| Metric | Counts |
| --- | --- |
| `falcosecurity_falco_talon_events_total` | events received |
| `falcosecurity_falco_talon_matches_total` | events that matched a rule |
| `falcosecurity_falco_talon_actions_total` | actions run |
| `falcosecurity_falco_talon_notifications_total` | notifications sent |
| `falcosecurity_falco_talon_outputs_total` | artifacts written to an output |

Comparing `events_total` with `matches_total` tells you how much of what Falco sends actually concerns your rules, and the `status` label on `actions_total` is what you want to alert on.

## The labels

Labels are only attached when they are relevant to the counter:

| Label | Meaning |
| --- | --- |
| `rule` | the Falco Talon rule that matched |
| `event` | the Falco rule that fired |
| `priority` | the priority of the Falco event |
| `source` | the source of the Falco event, such as `syscall` |
| `actionner` | the actionner used, such as `kubernetes:terminate` |
| `category` | the category of the actionner, such as `kubernetes` |
| `action` | the name of the action, as written in your rule |
| `notifier` | the notifier used |
| `target` | the output target |
| `status` | `success` or `failure` |

The fields of the event identifying the object concerned, such as `pod` and `namespace`, are added as labels too.

{{% alert title="Warning" color="warning" %}}
Labels such as `pod` carry a high cardinality: one time series per pod name. Keep that in mind when sizing the retention of your Prometheus, or drop them with a `metric_relabel_config`.
{{% /alert %}}

## Prometheus metrics

Falco Talon exposes a `/metrics` endpoint, on the same port as the one receiving the events:

```
# HELP falcosecurity_falco_talon_actions_total number of actions
# TYPE falcosecurity_falco_talon_actions_total counter
falcosecurity_falco_talon_actions_total{action="Disable outbound connections",actionner="kubernetes:networkpolicy",event="Unexpected outbound connection destination",namespace="default",otel_scope_name="github.com/falcosecurity/falco-talon",pod="demo",rule="Suspicious outbound connection",status="success"} 6
falcosecurity_falco_talon_actions_total{action="Terminate Pod",actionner="kubernetes:terminate",event="Unexpected outbound connection destination",namespace="default",otel_scope_name="github.com/falcosecurity/falco-talon",pod="demo",rule="Suspicious outbound connection",status="success"} 6
# HELP falcosecurity_falco_talon_events_total number of received events
# TYPE falcosecurity_falco_talon_events_total counter
falcosecurity_falco_talon_events_total{event="Unexpected outbound connection destination",otel_scope_name="github.com/falcosecurity/falco-talon",priority="Critical",source="syscall"} 12
# HELP falcosecurity_falco_talon_matches_total number of matched events
# TYPE falcosecurity_falco_talon_matches_total counter
falcosecurity_falco_talon_matches_total{event="Unexpected outbound connection destination",otel_scope_name="github.com/falcosecurity/falco-talon",priority="Critical",rule="Suspicious outbound connection",source="syscall"} 6
```

## OTEL metrics

The same counters can be pushed to an OpenTelemetry collector:

```yaml
otel:
  metrics_enabled: true
  collector_port: 4317
  collector_endpoint: localhost
  collector_use_insecure_grpc: true
  timeout: 10
```

See [Traces](/docs/installation_usage/traces/) to export the traces to the same collector.
