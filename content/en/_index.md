---
title: Falco Talon
description: The no-code response engine for Falco. Turn a runtime detection into a real action on your Kubernetes cluster, in milliseconds.
---

{{< blocks/cover title="Falco detects. Falco Talon responds." image_anchor="top" height="full" >}}
<p class="lead mt-4">The no-code response engine for Falco: turn a runtime detection into a real action on your Kubernetes cluster, in milliseconds.</p>

<a class="btn btn-lg btn-primary me-3 mb-4" href="/docs/getting-started/">
  Get started <i class="fas fa-arrow-alt-circle-right ms-2"></i>
</a>
<a class="btn btn-lg btn-secondary me-3 mb-4" href="https://github.com/falcosecurity/falco-talon">
  GitHub <i class="fab fa-github ms-2"></i>
</a>

<p class="td-ecosystem mt-5 mb-0">
  <span>Built for</span>
  <img class="td-ecosystem__falco" src="/images/brand/falco-teal-logo.svg" alt="Falco" width="132" height="70">
  <span class="td-ecosystem__sep">·</span>
  <span>Runs on</span>
  <img class="td-ecosystem__k8s" src="/images/brand/kubernetes-icon-color.svg" alt="Kubernetes" width="44" height="44">
  <span>Kubernetes</span>
</p>
<p class="small mt-2">An incubating project of the Falco ecosystem</p>

{{< blocks/link-down color="info" >}}
{{< /blocks/cover >}}

{{% blocks/lead color="primary" %}}
Falco tells you that a shell was just opened inside a production container.

**Then what?**

Falco Talon is what terminates that pod, applies a NetworkPolicy to cut its outbound traffic, collects its logs for forensics and reports it to Slack. It speaks to the Kubernetes API directly, from inside the cluster. You describe the response in YAML; there is no function to write, deploy or maintain.
{{% /blocks/lead %}}

{{% blocks/section color="white" type="row" %}}

{{% blocks/feature icon="fas fa-bolt" title="React in milliseconds" %}}
The actions ship with the binary and run in-process. No FaaS cold start between the detection and the response.
{{% /blocks/feature %}}

{{% blocks/feature icon="fas fa-code" title="Without writing code" %}}
Rules are YAML, in the same spirit as Falco's own, with append and override mechanisms, and hot reload.
{{% /blocks/feature %}}

{{% blocks/feature icon="fas fa-layer-group" title="Chain your actions" %}}
Collect the logs, then isolate the pod, then terminate it. Actions run in sequence and each one decides whether the next should run.
{{% /blocks/feature %}}

{{% /blocks/section %}}

{{% blocks/section color="white" %}}

<div class="col-12 text-center">
<h2 class="mb-4">How it works</h2>
<p class="lead mb-5">An event comes in, the rules decide, the actions run.</p>
</div>

{{< diagram src="architecture.svg" >}}

<div class="col-12 text-center mt-4">
<a class="btn btn-lg btn-primary" href="/docs/concepts/">Read the concepts</a>
</div>

{{% /blocks/section %}}

{{% blocks/section color="white" %}}

<div class="col-12 text-center">
<h2 class="mb-4">A rule, end to end</h2>
<p class="lead mb-5">This is the whole configuration needed to isolate and terminate a compromised pod, keeping its logs first.</p>
</div>

<div class="col-12 col-lg-10 mx-auto">

```yaml
- rule: Suspicious outbound connection
  description: Block suspicious outbound connections and terminate the pod
  match:
    rules:
      - Unexpected outbound connection destination
    priority: ">=Critical"
  actions:
    - action: Get last logs
      actionner: kubernetes:log
      parameters:
        tail_lines: 50
      output:
        target: aws:s3
        parameters:
          bucket: falco-forensics
          prefix: /logs/
    - action: Disable outbound connections
      actionner: kubernetes:networkpolicy
      ignore_errors: true
    - action: Terminate the pod
      actionner: kubernetes:terminate
      parameters:
        grace_period_seconds: 2
  notifiers:
    - slack
```

</div>

<div class="col-12 text-center mt-4">
<a class="btn btn-lg btn-primary" href="/docs/rules/">Learn the rule syntax</a>
</div>

{{% /blocks/section %}}

{{% blocks/section color="white" type="row" %}}

{{% blocks/feature icon="fas fa-hand-fist" title="17 built-in actionners" url="/docs/actionners/list/" %}}
Terminate, label, annotate, cordon, drain, delete, exec, run a script, capture a tcpdump or a sysdig, collect logs, download a file, apply a Kubernetes, Calico or Cilium network policy, invoke an AWS Lambda or a GCP function.
{{% /blocks/feature %}}

{{% blocks/feature icon="fas fa-bell" title="6 notifiers" url="/docs/notifiers/list/" %}}
Report what was done to Slack, SMTP, Loki, Elasticsearch, Kubernetes events or any webhook, with the context of both the event and the action.
{{% /blocks/feature %}}

{{% blocks/feature icon="fas fa-box-archive" title="4 outputs" url="/docs/outputs/list/" %}}
Store the artifacts produced by an action, such as logs or a packet capture, in AWS S3, GCP GCS, MinIO or on a local volume.
{{% /blocks/feature %}}

{{% /blocks/section %}}

{{% blocks/section color="white" type="row" %}}

{{% blocks/feature icon="fas fa-chart-line" title="Built for production" %}}
Prometheus metrics, OpenTelemetry metrics and traces, structured logs carrying a trace ID, and a deduplication mechanism that elects a leader when you run several replicas.
{{% /blocks/feature %}}

{{% blocks/feature icon="fas fa-plug" title="Fits your setup" %}}
Receive events straight from Falco, or through Falcosidekick if you already fan them out. Deploy it with the official Helm chart, on its own or as a Falco subchart.
{{% /blocks/feature %}}

{{% blocks/feature icon="fas fa-crosshairs" title="Respond precisely" %}}
Match on the rule name, the priority, the source, the tags or the output fields, so a single Falco rule can get a different response per namespace or workload.
{{% /blocks/feature %}}

{{% /blocks/section %}}

{{% blocks/section color="white" %}}

<div class="col-12 col-lg-10 mx-auto text-center">

<img class="td-brand-mark mb-4" src="/images/brand/kubernetes-icon-color.svg" alt="Kubernetes" width="120" height="120">

## It acts on Kubernetes

Falco Talon is a Kubernetes-native response engine. It runs as a Deployment in the cluster it protects, authenticates with a ServiceAccount, and talks to the API server itself, so a response is a Kubernetes operation rather than a call to something outside.

| It works on | To | 
| --- | --- |
| Pods | terminate, label, annotate, exec, run a script, collect logs, download a file, capture traffic |
| Nodes | cordon, drain, label, annotate |
| Network policies | isolate a pod with Kubernetes, Calico or Cilium |
| Audit events | delete the resource created by a suspicious `k8s_audit` event |

Each actionner documents the **RBAC rules it needs**, so you grant exactly the permissions the responses you wrote require, and nothing more. Deployment is a Helm chart, on its own or as a Falco sub-chart, and running several replicas is supported: a lease elects the one that acts.

</div>

{{% /blocks/section %}}

{{% blocks/section color="white" %}}

<div class="col-12 col-lg-10 mx-auto text-center">

<img class="td-brand-mark td-brand-mark--falco mb-3" src="/images/brand/falco-teal-logo.svg" alt="Falco" width="260" height="138">

<p class="td-tagline mb-4">Cloud Native Runtime Security</p>

## It starts with Falco

[Falco](https://falco.org) is the CNCF graduated project behind that line. It watches syscalls and the Kubernetes audit log, and fires an event when something looks wrong: a shell in a container, an unexpected outbound connection, a service account created out of nowhere.

Falco answers *what happened*. Falco Talon answers *what now*, with the event, its priority, its tags and its output fields as the material to decide.

If you do not run Falco yet, start there: the [Falco documentation](https://falco.org/docs/) gets you detecting in a few minutes, and Falco Talon plugs in afterwards, [directly or through Falcosidekick](/docs/installation_usage/falcosidekick/).

</div>

{{% /blocks/section %}}

{{% blocks/section color="dark" type="row" %}}

{{% blocks/feature icon="fab fa-slack" title="Come and discuss" url="https://kubernetes.slack.com/messages/falco" %}}
The Falco maintainers are on the Kubernetes Slack, in the #falco channel. Join us for help, or just to chat.
{{% /blocks/feature %}}

{{% blocks/feature icon="fab fa-github" title="Contributions welcome" url="https://github.com/falcosecurity/falco-talon" %}}
Development happens on GitHub, through [pull requests](https://github.com/falcosecurity/falco-talon/pulls). New contributors are always welcome.
{{% /blocks/feature %}}

{{% blocks/feature icon="fas fa-book" title="Read the docs" url="/docs/" %}}
Installation, rule syntax, the list of every actionner with the permissions it needs, and the configuration reference.
{{% /blocks/feature %}}

{{% /blocks/section %}}
