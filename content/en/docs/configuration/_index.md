---
title: Configuration
weight: 8
description: The static configuration of Falco Talon
---

The static configuration of `Falco Talon` is set with a `.yaml` file (default: `/etc/falco-talon/config.yaml`, overridden with the `-c` flag) or with environment variables.

Every setting has an environment variable counterpart: take the setting, uppercase it and replace the dots with underscores. `otel.collector_endpoint` becomes `OTEL_COLLECTOR_ENDPOINT`.

## Server

| Setting | Env var | Default | Description |
| --- | --- | :---: | --- |
| `listen_address` | `LISTEN_ADDRESS` | `0.0.0.0` | Address the server listens on |
| `listen_port` | `LISTEN_PORT` | `2803` | Port the server listens on |
| `rules_files` | `RULES_FILES` | `/etc/falco-talon/rules.yaml` | Rules files to load, in order |
| `watch_rules` | `WATCH_RULES` | `true` | Reload the rules when their files change |
| `print_all_events` | `PRINT_ALL_EVENTS` | `false` | Log every received event, not only those that match |
| `kubeconfig` | `KUBECONFIG` | n/a | Kube config file, only when `Falco Talon` runs outside Kubernetes |
| `log_format` | `LOG_FORMAT` | `color` | Log format: `text`, `color` or `json` |

The server exposes three endpoints on `listen_address:listen_port`: `/` receives the events, `/healthz` answers the probes, and `/metrics` serves the Prometheus metrics.

## Deduplication

| Setting | Env var | Default | Description |
| --- | --- | :---: | --- |
| `deduplication.leader_election` | `DEDUPLICATION_LEADER_ELECTION` | `true` | Elect a leader to deduplicate across replicas (Kubernetes only) |
| `deduplication.time_window_seconds` | `DEDUPLICATION_TIME_WINDOW_SECONDS` | `5` | Window during which identical events are considered duplicates |

## Observability

| Setting | Env var | Default | Description |
| --- | --- | :---: | --- |
| `otel.traces_enabled` | `OTEL_TRACES_ENABLED` | `false` | Export the traces |
| `otel.metrics_enabled` | `OTEL_METRICS_ENABLED` | `false` | Export the metrics |
| `otel.collector_endpoint` | `OTEL_COLLECTOR_ENDPOINT` | `localhost` | Address of the OTEL collector |
| `otel.collector_port` | `OTEL_COLLECTOR_PORT` | `4317` | Port of the OTEL collector |
| `otel.collector_use_insecure_grpc` | `OTEL_COLLECTOR_USE_INSECURE_GRPC` | `false` | Use an insecure gRPC connection |
| `otel.timeout` | `OTEL_TIMEOUT` | `10` | gRPC timeout in seconds |

## Notifiers

| Setting | Env var | Default | Description |
| --- | --- | :---: | --- |
| `default_notifiers` | `DEFAULT_NOTIFIERS` | n/a | Notifiers enabled for every rule |
| `notifiers.<name>.<setting>` | `NOTIFIERS_<NAME>_<SETTING>` | n/a | Settings of each notifier |

The settings available for each notifier are listed in the [list of notifiers](/docs/notifiers/list/).

## Cloud providers and object stores

| Setting | Env var | Default | Description |
| --- | --- | :---: | --- |
| `aws.role_arn` | `AWS_ROLE_ARN` | n/a | Role to assume for the AWS actions |
| `aws.external_id` | `AWS_EXTERNAL_ID` | n/a | External ID used to assume the role; ignored when `aws.role_arn` is not set |
| `aws.region` | `AWS_REGION` | n/a | Region to use; falls back to the provider credential chain |
| `aws.access_key` | `AWS_ACCESS_KEY` | n/a | Access key; falls back to the provider credential chain |
| `aws.secret_key` | `AWS_SECRET_KEY` | n/a | Secret key; falls back to the provider credential chain |
| `gcp.region` | `GCP_REGION` | n/a | Region to use for the GCP actions |
| `gcp.credentials_path` | `GCP_CREDENTIALS_PATH` | n/a | Path to the GCP credentials file |
| `minio.endpoint` | `MINIO_ENDPOINT` | n/a | Endpoint of the MinIO server |
| `minio.access_key` | `MINIO_ACCESS_KEY` | n/a | Access key, to be set along `minio.secret_key` |
| `minio.secret_key` | `MINIO_SECRET_KEY` | n/a | Secret key, to be set along `minio.access_key` |
| `minio.use_ssl` | `MINIO_USE_SSL` | `false` | Use SSL |

{{% alert title="Warning" color="warning" %}}
Credentials do not belong in a `config.yaml` committed to a repository. Prefer the environment variables, fed by a Kubernetes secret, or the credential chain of the provider with a workload identity.
{{% /alert %}}

## Example

```yaml
listen_address: "0.0.0.0" # default: "0.0.0.0"
listen_port: 2803 # default: 2803
rules_files:
  - "/etc/falco-talon/rules.yaml"
# kubeconfig: "~/.kube/config" # only if Falco Talon runs outside Kubernetes
log_format: "color" # text, color or json (default: color)
watch_rules: true # reload when the rules files change (default: true)
print_all_events: false # log all received events, not only those that match

otel:
  traces_enabled: true
  metrics_enabled: true
  collector_endpoint: localhost
  collector_port: 4317
  collector_use_insecure_grpc: false
  timeout: 10

deduplication:
  leader_election: true # elect a leader for the cluster mode (Kubernetes only)
  time_window_seconds: 5 # deduplication time window, in seconds

default_notifiers: # enabled for every rule
  - k8sevents

aws:
  role_arn: arn:aws:iam::<account_number>:role/<role_name>
  external_id: <external_id>
  region: <region>

minio:
  endpoint: <endpoint>
  access_key: <access_key>
  secret_key: <secret_key>
  use_ssl: false

notifiers:
  slack:
    webhook_url: "https://hooks.slack.com/services/XXXX"
    icon: "" # default: "https://upload.wikimedia.org/wikipedia/commons/2/26/Circaetus_gallicus_claw.jpg"
    username: "" # default: "Falco Talon"
    footer: "" # default: "http://github.com/falcosecurity/falco-talon"
    format: long # default: long
  webhook:
    url: "" # address of the webhook endpoint
  smtp:
    host_port: "" # host:port of the SMTP server
    from: "" # from header
    to: "" # recipients
    user: "" # user
    password: "" # password
    format: "html" # html or text
```

See the [list of notifiers](/docs/notifiers/list/) for the settings of each notifier.
