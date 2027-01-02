---
title: Contexts
weight: 10
description: >
  Available contexts for the actionners
---

The `context` is made of elements taken from the original `Falco` event, from `Falco Talon` itself and from other sources. These elements configure the `actions` dynamically: they are all exposed as environment variables, which can be used as tokens in the `parameters` of the `actions`.

Except for those coming from `Falco`, all of them are also injected into a `context` section of the original JSON payload before the action runs. This is what allows an `actionner` relying on a third-party system, such as `aws:lambda`, to receive both the original `Falco` event and what `Falco Talon` did with it.

Example:
```json
{
    "output": "14:37:27.505989596: Warning Detected ptrace PTRACE_ATTACH attempt (proc_pcmdline=%proc.pcmdline evt_type=%evt.type user=%user.name user_uid=%user.uid user_loginuid=%user.loginuid process=%proc.name proc_exepath=%proc.exepath parent=%proc.pname command=%proc.cmdline terminal=%proc.tty exe_flags=%evt.arg.flags %container.info)",
    "priority": "WARNING",
    "rule": "PTRACE attached to process",
    "time": "2023-12-20T14:37:27.505989596Z",
    "output_fields": {
        "container.info": "container.info",
        "evt.arg.flags": "evt.arg.flags",
        "evt.type": "evt.type",
        "proc.cmdline": "proc.cmdline",
        "proc.exepath": "proc.exepath",
        "proc.name": "proc.name",
        "proc.pcmdline": "proc.pcmdline",
        "proc.pname": "proc.pname",
        "proc.tty": "proc.tty",
        "user.loginuid": "user.loginuid",
        "user.name": "user.name",
        "user.uid": "user.uid"
    },
    "hostname": "host-7.local",
    "source": "syscalls",
    "tags": [
        "maturity_stable",
        "host",
        "container",
        "process",
        "mitre_privilege_escalation",
        "T1055.008"
    ],
    "context": {
        "falco-talon.rule": "myrule",
        "falco-talon.rule.continue": true,
        "falco-talon.rule.dryrun": false,
        "falco-talon.rule.action": "myaction",
        "falco-talon.rule.actionner": "category:action",
        "falco-talon.rule.action.continue": true,
        "falco-talon.rule.action.ignore_errors": false,
        "falco-talon.rule.action.parameters": "{\"param1\": true, \"param2\": \"value2\", \"param3\": 10}",
    }
}
```

{{% alert title="Info" color="info" %}}
Exposing this information as environment variables is what lets you use it as tokens in actionners such as `kubernetes:script` or `kubernetes:download`.
Its presence in the `context` section of the JSON payload is what makes it available to actionners relying on third parties, such as `aws:lambda`.
{{% /alert %}}

### Falco

The environment variables coming from `Falco` are:
- `PRIORITY`: the priority of the Falco event
- `HOSTNAME`: the hostname where the Falco event occurred
- `SOURCE`: the source of the Falco event
- `RULE`: the name of the rule that created the Falco event
- `TAGS`: a comma-separated list of the tags associated with the Falco event
- all the `OutputFields` of the Falco event, in uppercase, with the dots replaced by `_` and the brackets `[ ]` removed, for example:
  - `fd.name` becomes `FD_NAME`
  - `proc.args[0]` becomes `PROC_ARGS_0`

### Falco Talon

The environment variables coming from `Falco Talon` are:
- `FALCO_TALON_RULE`: the name of the Falco Talon rule that matches
- `FALCO_TALON_RULE_CONTINUE`: whether the rule lets the following rules be evaluated
- `FALCO_TALON_RULE_DRYRUN`: whether the rule runs in dry-run mode
- `FALCO_TALON_RULE_ACTION`: the name of the action being run
- `FALCO_TALON_RULE_ACTION_CONTINUE`: whether the action lets the following actions run
- `FALCO_TALON_RULE_ACTION_IGNORE_ERRORS`: whether the action ignores its errors
- `FALCO_TALON_RULE_ACTION_PARAMETERS`: a JSON payload with the parameters of the action
- `FALCO_TALON_RULE_ACTIONNER`: the actionner used by the action

On top of these, some `actionners` accept extra sources of information.

### Other sources (optional)

#### AWS

For injecting some information retrieved from AWS IMDS, use the source: `aws` (lower case).

In the `context` section of the payload:
```json
    "context": {
        "aws.instance_profile_arn": "arn:aws:iam::123456789012:instance-profile/myprofile",
        "aws.instance_profile_id": "myprofileid",
        "aws.region": "us-east-1",
    }
```

As env vars:
  - `AWS_INSTANCE_PROFILE_ARN`
  - `AWS_INSTANCE_PROFILE_ID`
  - `AWS_REGION`

#### k8snode

For injecting some information retrieved from the node, use the source: `k8snode`.

In the `context` section of the payload:
```json
    "context": {
        "node.hostname": "hostname",
        "node.instancetype": "instancetype",
        "node.role": "worker",
        "node.topology.zone": "zonea",
        "node.topology.region": "region",
        "node.spec.providerid": "id",
    }
```

As env vars:
  - `NODE_HOSTNAME`
  - `NODE_INSTANCETYPE`
  - `NODE_ROLE`
  - `NODE_TOPOLOGY_ZONE`
  - `NODE_TOPOLOGY_REGION`
  - `NODE_SPEC_PROVIDERID`
