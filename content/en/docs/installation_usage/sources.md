---
title: Installation from the sources
description: How to build and run Falco Talon locally from the sources
weight: 2
---

Building from the sources is what you want to develop on Falco Talon, or to run it outside Kubernetes against a remote cluster. For a normal deployment, use the [Helm chart](/docs/installation_usage/helm/).

## Requirements

* [Go](https://go.dev/) 1.23 or later
* [Mage](https://magefile.org/), which drives the build targets
* [ko](https://github.com/ko-build/ko), only to build the container images

## Build the binary

```shell
git clone https://github.com/falcosecurity/falco-talon.git
cd falco-talon
mage build:local
```

The binary is produced as `./falco-talon`, with the version, the commit and the build date embedded, which `falco-talon version` prints back.

A plain `go build .` works too, but the version information is then left empty.

## Run it

Falco Talon needs a configuration file and at least one rules file. The repository ships examples of both:

```shell
./falco-talon server -c config_example.yaml -r rules.yaml
```

When it runs outside a cluster, it has no in-cluster credentials, so point it at your kubeconfig:

```yaml
kubeconfig: "~/.kube/config"
```

Check that it answers before sending it anything real:

```shell
curl http://localhost:2803/healthz
```

You can then replay an event by hand, which is the quickest way to test a rule without waiting for Falco to fire:

```shell
curl -X POST http://localhost:2803/ \
  -H 'Content-Type: application/json' \
  -d '{
    "rule": "Terminal shell in container",
    "priority": "Notice",
    "source": "syscall",
    "output": "A shell was spawned in a container",
    "output_fields": {
      "k8s.ns.name": "default",
      "k8s.pod.name": "demo"
    },
    "tags": ["container", "shell"]
  }'
```

{{% alert title="Warning" color="warning" %}}
That request makes Falco Talon run the real actions of any rule it matches. Use `dry_run: true` on the rule, or a throwaway cluster.
{{% /alert %}}

## Build the container images

`ko` builds the images and loads them into the local Docker daemon:

```shell
mage build:images
```

## Develop against a full stack

The repository provides a [Docker Compose stack](https://github.com/falcosecurity/falco-talon/tree/main/deployment/compose) with everything needed to see the metrics and the traces of a local Falco Talon: Grafana on port 3000, Prometheus on 9090, MinIO on 9001, an OTEL collector and Grafana Tempo.

```shell
cd deployment/compose
docker compose up -d
```

## Other commands

```shell
mage test       # run the tests
mage lint:run   # run the linter
mage lint:fix   # run the linter and fix what it can
```
