---
title: Actionners
weight: 6
description: >
  Actionners are the built-in actions Falco Talon can run
---

The `Actionners` define the actions to apply when an event matches a rule, and are named with the pattern `category:action`.

The `category` groups the `actions` sharing a client, which avoids initialising it several times (one Kubernetes API client, one AWS session, and so on).

Each `actionner` is configured with `parameters`, a map of values passed to the action. The values can be a string, a list (array) or a map (map[string]string). 

Example: 
```yaml
- action: Terminate the pod
  actionner: kubernetes:terminate
  parameters:
    grace_period_seconds: 5
    ignore_daemonsets: true
    ignore_statefulsets: true
    min_healthy_replicas: 33%

- action: Label the pod
  actionner: kubernetes:label
  parameters:
    labels:
      suspicious: true

- action: Get logs
  actionner: kubernetes:log
  output:
    target: minio:s3
    parameters:
      bucket: my-bucket
      prefix: /logs/

- action: Run Lambda
  actionner: aws:lambda
  parameters:
    aws_lambda_name: my-function
    aws_lambda_alias_or_version: $LATEST
  additional_contexts:
    - aws
    - k8snode
```

{{% alert title="Warning" color="warning" %}}
Some actionners have by default the setting `Continue` set by default to `false`, this stops the evaluation of the next actions of the rule. It can be overridden.
{{% /alert %}}

### Contexts

Some `actionners` let you specify which sources to use to inject elements in the `context` field of the event payload, before triggering the action. The context of `Falco Talon` (the rule name, the action name, the action parameters, etc) are injected anyway.

### Outputs

Some `actionners` allow or require to specify a destination for the generated/collected artifacts. See [here](/docs/outputs) to know more.

### aws

{{% alert title="Warning" color="warning" %}}
You must configure the `aws` section of the config.yaml to enable this injection.
{{% /alert %}}

Elements:
  - `aws.instance_profile_arn`
  - `aws.instance_profile_id`
  - `aws.region`

### k8snode

Elements:
  - `node.hostname`
  - `node.instancetype`
  - `node.role`
  - `node.topology.region`
  - `node.topology.zone`
  - `node.spec.providerid`
