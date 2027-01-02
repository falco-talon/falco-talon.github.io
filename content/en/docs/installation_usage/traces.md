---
title: Traces
description: Export OpenTelemetry traces to follow what Falco Talon did with an event
weight: 6
---

Falco Talon can export OpenTelemetry traces. A trace starts when an event is received and carries every action it triggered, which is the quickest way to see why a rule did, or did not, do what you expected.

![A Falco Talon trace in Grafana: the received event, then a span per action it triggered](../images/traces_grafana.png)

Enable them in the `config.yaml`, and set the address and the port of your OTEL collector:

```yaml
otel:
  traces_enabled: true
  collector_port: 4317
  collector_endpoint: localhost
  collector_use_insecure_grpc: true
  timeout: 10
```

{{% alert title="Info" color="info" %}}
A trace is emitted for every event received by Falco Talon, matching or not. To keep only the traces that led to actions, configure the OTEL Collector to do some [tail sampling](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/main/processor/tailsamplingprocessor/README.md) 

```yaml
...
processors:
  batch:
  tail_sampling:
    decision_wait: 1s
    num_traces: 200
    policies:
      [
        {
          name: ignore-unmatched,
          type: ottl_condition,
          ottl_condition: {
            error_mode: ignore,
            span: [
              "IsMatch(name, \"match\")"
            ]
          }
        }
      ]
service:
  pipelines:
    traces:
      ...
      processors: [tail_sampling, batch]
      ...
...
```
{{% /alert %}}

The same `trace_id` appears in the structured logs and in the `context` injected into the actions, so a trace can be correlated with the logs of the same event.

See [Metrics](/docs/installation_usage/metrics/) to send the metrics to the same collector.
