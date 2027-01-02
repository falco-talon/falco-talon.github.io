---
title: Getting started
description: Install Falco Talon and trigger your first automated response
weight: 2
---

This page takes you from an empty cluster to a first automated response: a shell opened in a container gets the pod labelled, and you see it happen.

It assumes you have a Kubernetes cluster, `kubectl` and `helm`.

## 1. Install Falco and Falco Talon

The simplest path is to let the Falco chart deploy both, since Falco Talon is available as one of its response actions:

```shell
helm repo add falcosecurity https://falcosecurity.github.io/charts
helm repo update falcosecurity
```

Create a `values.yaml` holding your first rule:

```yaml
tty: true

responseActions:
  enabled: true

falco-talon:
  config:
    rulesOverride: |
      - rule: Label a suspicious pod
        description: Label any pod where a shell is opened, outside the system namespaces
        match:
          rules:
            - Terminal shell in container
          output_fields:
            - k8s.ns.name!=kube-system, k8s.ns.name!=falco
        actions:
          - action: Label the pod
            actionner: kubernetes:label
            parameters:
              labels:
                suspicious: "true"
```

Then install the whole stack:

```shell
helm upgrade --install falco falcosecurity/falco --namespace falco --create-namespace -f values.yaml
```

{{% alert title="Info" color="info" %}}
Deploying Falco Talon as a Falco sub-chart requires the Falco chart [6.0.0](https://github.com/falcosecurity/charts/blob/falco-6.0.0/charts/falco/Chart.yaml) or later. You can also [install it on its own](/docs/installation_usage/helm/).
{{% /alert %}}

Check that everything is running:

```shell
kubectl get pods -n falco
```

## 2. Understand what you just declared

{{< diagram src="rule-anatomy.svg" caption="The `match` section decides which events concern the rule; the `actions` list decides what happens." >}}

The rule says: when Falco fires `Terminal shell in container`, and the event did not come from the `kube-system` or `falco` namespaces, add the label `suspicious=true` to the pod concerned.

Two details matter here:

* The `output_fields` entries on a single line are combined with an `AND`: both namespaces must differ. Writing them on two lines would mean `OR`, which would always be true.
* `kubernetes:label` defaults to `continue: true`, so other rules keep being evaluated afterwards. Actionners such as `kubernetes:terminate` default to `false` and stop the sequence.

## 3. Trigger it

Open a shell in any pod outside the system namespaces. A plain `nginx` will do:

```shell
kubectl run demo --image=nginx --restart=Never
kubectl exec -it demo -- /bin/sh
```

Falco detects the shell, sends the event to Falco Talon, and the rule matches.

## 4. See the result

The pod carries the label:

```shell
kubectl get pod demo --show-labels
```

And the Falco Talon logs tell you what it did, with the trace ID tying the event to its actions:

```shell
kubectl logs -n falco -l app.kubernetes.io/name=falco-talon
```

A successful action looks like this, the fields coming from the structured logger:

```
2027-01-02T10:12:41+01:00 INF action rule=Label a suspicious pod event=Terminal shell in container actionner=kubernetes:label action=Label the pod status=success trace_id=8f1c… pod=demo namespace=default
```

Clean up when you are done:

```shell
kubectl delete pod demo
```

## 5. Go further

Now that the loop is closed, the interesting part is the response itself:

* Browse the [list of actionners](/docs/actionners/list/) to see what can be done: isolating a pod with a network policy, collecting its logs to S3, capturing its traffic, draining a node, invoking a Lambda.
* Learn the [rule syntax](/docs/rules/) to chain several actions and control when the sequence stops.
* Add a [notifier](/docs/notifiers/list/) so the team hears about it in Slack rather than in the logs.
* Use `dry_run: true` on a rule to see what would happen without touching anything.

{{% alert title="Tip" color="info" %}}
Validate your rules before deploying them, which also works well in CI:

```shell
falco-talon rules check -r rules.yaml
```
{{% /alert %}}
