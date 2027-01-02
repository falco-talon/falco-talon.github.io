---
title: Rules
weight: 5
description: >
  The rules define the mapping between the Falco events and the actions to run
---

{{% alert title="Info" color="info" %}}
The rules are evaluated from top to bottom.

Multiple rules files can be used by repeating the `-r` flag: the first file is overridden by the following ones (strings are replaced, lists are appended, and so on).
{{% /alert %}}

{{% alert title="Info" color="info" %}}
If the setting `watch_rules` is set to `true`, `Falco Talon` watches the rules files and hot reloads them when they change.
{{% /alert %}}

{{< diagram src="rule-anatomy.svg" caption="A rule is a match section and a list of actions run in sequence." >}}


## Syntax

The syntax for the rules files is:

```yaml
- action: <string,required>
  description: <string>
  actionner: <string,required>
  continue: <bool>
  ignore_errors: <bool>
  additional_contexts:
    - <string>
  parameters:
    <string>: <string>
    <string>:
      - <string>
      - <string>
    <string>:
      <string>: <string>
      <string>: <string>

- rule: <string,required>
  description: <string>
  match:
    rules:
      - <string>
      - <string>
    priority: <string>
    source: <string>
    tags:
      - <string>, <string>, <string>
      - <string>, <string>
    output_fields:
      - <string>=<string>, <string>=<string>
      - <string>!=<string>, <string>=<string>
  continue: <bool>
  dry_run: <bool>
  actions:
    - action: <string,required>
    - action: <string,required>
      description: <string>
      actionner: <string,required>
      continue: <bool>
      ignore_errors: <bool>
      parameters:
        <string>: <any>
        <string>:
          - <any>
          - <any>
        <string>:
          <string>: <any>
          <string>: <any>
      output:
        target: <string,required>
        parameters:
          <string>: <any>
          <string>: <any>
  notifiers:
    - <string>
    - <string>
```

The rules files contain two types of blocks:

* `action`: defines an action that can be reused by several rules
* `rule`: defines a rule to match against events, and the actions to run

## Action

For the `action` block, the settings are:

* `action`: (*required*) name of the action
* `description`: description of the action (for the reader only)
* `actionner`: (*required*) name of the actionner to use
* `continue`: if `false`, no further action of the rule is run after this one. When it is not set, the default value of the actionner applies, which is documented for each of them in the [list](/docs/actionners/list/)
* `ignore_errors`: if `true`, an error raised by this action does not stop the sequence
* `additional_contexts`: (*list*) extra sources of information to inject into the event before the action runs, such as `aws` or `k8snode`. Only the actionners documented with `Use context: true` honour it, see [Contexts](/docs/actionners/contexts/)
* `parameters`: key:value map of parameters for the action; a value can be a string, a list or a map
* `output`: defines where to store the artifact that the actionner may have created or downloaded
  * `target`: (*required*) the name of the target used as output
  * `parameters`: key:value map of parameters for the output

{{% alert title="Warning" color="warning" %}}
`continue` stops the sequence when it is set to `false`, and lets it go on when it is set to `true`. Several actionners default to `false`, which means they stop the rule after they have run unless you explicitly set `continue: true`.
{{% /alert %}}

## Rule

For the `rule` block, the settings are:

* `rule`: (*required*) name of your rule
* `description`: description of the rule (for the reader only)
* `match`: the section defining the criteria to match. The criteria are combined with an `AND` logic: an event must satisfy all of them
  * `rules`: (*list*, `OR` logic) Falco rule names to match. If empty, all rules match
  * `priority`: priority to match, with the operators `=` (default when none is given), `>`, `>=`, `<` and `<=`, for example `>=Critical`, `<Warning` or `Debug`. If empty, all priorities match
  * `source`: source of the event to match, such as `syscall` or `k8saudit`. If empty, all sources match
  * `tags`: (*list*, `OR` logic) comma-separated lists of tags to match (`AND` logic inside a list). If empty, all tags match
  * `output_fields`: (*list*, `OR` logic) comma-separated lists of `key=value` or `key!=value` for the output fields to match (`AND` logic inside a list). If empty, all output fields match
* `actions`: (*required*) the list of actions to run in sequence; each one can refer to an `action` block or be defined inline. The settings are the same as in the `action` block above
* `continue`: if `false`, no further rule is evaluated once this rule has been triggered. Default is to keep evaluating the following rules
* `dry_run`: if `true`, the rule still matches but its actions are not run: each one is logged with `no action, dry-run is enabled` and no notification is sent (default: `false`)
* `notifiers`: list of notifiers to enable for this rule, in addition to the default ones

## Example

The manifest below declares two reusable actions, `Terminate Pod` and `Disable outbound connections`:

1. `Terminate Pod` gracefully terminates the offending workload with `kubernetes:terminate`.
2. `Disable outbound connections` enforces a Kubernetes NetworkPolicy through `kubernetes:networkpolicy`.

They are then chained by a rule that triggers when the Falco rule [Unexpected outbound connection destination](https://thomas.labarussias.fr/falco-rules-explorer/?hash=8737710b2ecff31abe493a9496a76939) fires: the logs of the pod are collected to an S3 bucket first, because terminating the pod would destroy them.

```yaml
- action: Terminate Pod
  description: terminate the pod if it doesn't belong to a statefulset
  actionner: kubernetes:terminate
  parameters:
    ignore_daemonsets: false
    ignore_statefulsets: true

- action: Disable outbound connections
  actionner: kubernetes:networkpolicy
  parameters:
    allow_cidr:
      - "192.168.1.0/24"
      - "172.17.0.0/16"
      - "10.0.0.0/32"

- rule: Suspicious outbound connection
  description: Block suspicious outbound connections and terminate the pod
  match:
    rules:
      - Unexpected outbound connection destination
  actions:
    - action: Get last logs
      actionner: kubernetes:log
      parameters:
        tail_lines: 10
      output:
        target: aws:s3
        parameters:
          bucket: my-bucket
          prefix: /logs/
    - action: Disable outbound connections
      ignore_errors: true
    - action: Terminate Pod # refers to the reusable action above
      parameters:
        grace_period_seconds: 2
```

{{% alert title="Info" color="info" %}}
The order of the actions matters: `kubernetes:log` runs before `kubernetes:terminate`, otherwise the pod would be gone before its logs could be collected.
{{% /alert %}}
