---
title: Connect Falcosidekick to Falco Talon
description: How to receive the Falco events through Falcosidekick
weight: 3
---

[Falcosidekick](https://github.com/falcosecurity/falcosidekick) fans the Falco events out to many destinations. If you already run it, routing the events to Falco Talon through it avoids configuring a second output in Falco itself.

Falco Talon does not care which one it receives its events from: both post the same JSON payload to the same endpoint.

{{< diagram src="event-sources.svg" caption="Either Falco posts to Falco Talon directly, or Falcosidekick forwards the events it already receives." >}}

## Configure it

Falcosidekick enables its Talon output as soon as an address is set. When both are installed in the `falco` namespace with the Falco chart:

```shell
helm install falco falcosecurity/falco --namespace falco \
  --create-namespace \
  --set tty=true \
  --set falcosidekick.enabled=true \
  --set falcosidekick.config.talon.address=http://falco-talon:2803
```

The address is the Kubernetes Service of Falco Talon and its listening port, `2803` by default. Adjust the hostname if you installed it under a different release name or in another namespace, for instance `http://falco-talon.falco.svc.cluster.local:2803`.

## Which one should you choose?

| | Falco to Falco Talon | Falco to Falcosidekick to Falco Talon |
| --- | --- | --- |
| Components in the path | One fewer | Falcosidekick must stay healthy |
| Other destinations | Falco has to be configured for each | Already handled by Falcosidekick |
| Filtering before Falco Talon | None, every event arrives | Falcosidekick can filter by priority |

Both are supported. Sending the events directly is the shortest path; going through Falcosidekick makes sense when it is already the place where your events are routed.

{{% alert title="Info" color="info" %}}
Whichever path you choose, the matching still happens in Falco Talon. A `minimumpriority` set on the Falcosidekick output filters events before they ever reach your rules.
{{% /alert %}}
