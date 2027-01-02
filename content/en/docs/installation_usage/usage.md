---
title: Usage
description: Running the server and using the CLI to check and inspect your rules
weight: 4
---

The `falco-talon` binary is both the server and a small toolbox. The toolbox is what you want in CI: it validates your rules before they reach a cluster.

```shell
falco-talon [command] -c <config file> -r <rules file>
```

| Flag | Default | Purpose |
| --- | --- | --- |
| `-c`, `--config` | `/etc/falco-talon/config.yaml` | Configuration file |
| `-r`, `--rules` | `/etc/falco-talon/rules.yaml` | Rules file; repeat the flag to merge several |

| Command | Does |
| --- | --- |
| `server` | Starts the server listening for events |
| `rules check` | Validates the rules files and exits |
| `rules print` | Prints the result of merging the rules files |
| `actionners list` | Lists the available actionners |
| `notifiers list` | Lists the available notifiers |
| `outputs list` | Lists the available outputs |
| `version` | Prints the version |

## Start the server

```shell
falco-talon server -c config.yaml -r rules.yaml
```

This is what the container image runs. Everything else is meant for a terminal or a pipeline.

## Check the rules

`rules check` parses the rules, resolves the actionners they refer to and validates their parameters. It exits non-zero on the first problem, which makes it usable as a CI step:

```shell
$ falco-talon rules check -r rules.yaml -r rules_override.yaml

2024-09-03T16:03:51+02:00 INF rules result="rules file valid"
```

A broken rule is reported with the action and the actionner at fault:

```shell
$ falco-talon rules check -r rules.yaml -r rules_override.yaml

2024-09-03T16:04:53+02:00 ERR rules error="unknown actionner" action="Tests" actionner=kubernetes:wrong rule="Test bad actionner"
2024-09-03T16:04:53+02:00 FTL rules error="invalid rules"
```

{{% alert title="Tip" color="info" %}}
Run this on every pull request touching your rules. It catches an unknown actionner, a misspelled parameter or an invalid priority before the rules are loaded by a running cluster.
{{% /alert %}}

## See the result of a merge

When several rules files are loaded, the later ones override the earlier: strings are replaced, lists are appended. `rules print` shows what the engine ends up with, which is the quickest way to understand why an override did not do what you expected:

```shell
falco-talon rules print -r rules.yaml -r rules_override.yaml
```

## List what is available

These three commands print what the binary supports, including the parameters of each item. They are a faster answer than this website when you are already in a terminal, and they always match the version you run:

```shell
falco-talon actionners list
falco-talon notifiers list
falco-talon outputs list
```

## Full help

Every command accepts `--help`:

```shell
$ falco-talon --help

Falco Talon is a Response Engine for managing threats in Kubernetes
It enhances the solutions proposed by Falco community with a dedicated,
no-code solution. With easy rules, you can perform actions over compromised pods.

Usage:
  falco-talon [command]

Available Commands:
  actionners  Manage the actionners
  completion  Generate the autocompletion script for the specified shell
  help        Help about any command
  notifiers   Manage the Notifiers
  outputs     Manage the Outputs
  rules       Manage Falco Talon rules
  server      Start Falco Talon server
  version     Print version of Falco Talon.

Flags:
  -c, --config string       Falco Talon Config File (default "/etc/falco-talon/config.yaml")
  -h, --help                help for falco-talon
  -r, --rules stringArray   Falco Talon Rules File (default [/etc/falco-talon/rules.yaml])

Use "falco-talon [command] --help" for more information about a command.
```
