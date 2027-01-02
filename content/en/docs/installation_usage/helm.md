---
title: Installation in k8s with Helm
description: How to install Falco Talon in Kubernetes with Helm
weight: 2
---

The Helm chart is available in the official [`falcosecurity/charts`](https://github.com/falcosecurity/charts/tree/master/charts/falco-talon) repository. Two config files drive it:

* `values.yaml` configures the static settings of `Falco Talon` and its deployment
* `rules.yaml` holds the rules

{{< diagram src="deployment.svg" caption="Falco runs on every node and posts its events to the Falco Talon Service; Falco Talon acts on the cluster through its ServiceAccount." >}}

{{% alert title="Info" color="info" %}}
If your `values.yaml` contains `watchRules: true`, the `Falco Talon` pods detect the changes in the rules and reload them without restarting.
{{% /alert %}}

### Install

To install Falco Talon, first add the chart repository:
```shell
helm repo add falcosecurity https://falcosecurity.github.io/charts
```

If you already have the repository configured, update it:
```bash 
helm repo update falcosecurity
```

Then deploy the **falcosecurity/falco-talon** chart:

```shell
helm upgrade --install falco-talon falcosecurity/falco-talon
```

Check that the pods are running:
```bash
kubectl get pods -n <namespace> | grep falco-talon
```

### Installing as a Falco sub-dependency

To install Falco Talon as a Falco sub-chart, the way Falcosidekick is installed, set this in the Falco **values.yaml**:
```yaml
responseActions:
  enabled: true

falco-talon:
  ## example configuration with rulesOverride
  config:
    rulesOverride: |
      - action: Terminate Pod
        actionner: kubernetes:terminate
        parameters:
          ignore_daemonsets: true
          ignore_statefulsets: true
          grace_period_seconds: 20
      - rule: Terminal shell in container
        description: >
          Label the pod outside kube-system and falco namespaces if a shell is started inside
        match:
          rules:
          - Terminal shell in container
          output_fields:
          - k8s.ns.name!=kube-system, k8s.ns.name!=falco
        actions:
          - action: Terminate Pod
```

{{% alert title="Info" color="info" %}}
This requires version [6.0.0](https://github.com/falcosecurity/charts/blob/falco-6.0.0/charts/falco/Chart.yaml) of the Falco chart, or later.
{{% /alert %}}