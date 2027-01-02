---
title: Notifiers
weight: 7
description: >
  Notifiers are the built-in destinations where Falco Talon reports what it did
---

A `notifier` reports the result of an action: which rule matched, which action ran, on which object, and whether it succeeded.

Notifiers are enabled in two places:

* `default_notifiers` in the configuration file enables them for every rule;
* the `notifiers` field of a rule adds more, for that rule only.

Their settings live in the `notifiers` section of the configuration file. See the [list of notifiers](/docs/notifiers/list/) for the settings of each one.

Example:
```yaml
default_notifiers: # these notifiers will be enabled for all rules
  - k8sevents
  - loki
  - smtp
  - elasticsearch

notifiers:
  loki:
    url: https://logs-prod-eu-west-0.grafana.net
    user: 99999
    api_key: xxxxx
  smtp:
    host_port: localhost:1025
    from: falco@falcosecurity.org
    to: user@test.com, other@test.com
    # user: test
    # password: test
    format: html
    tls: false
  elasticsearch:
    url: http://localhost:9200
    create_index_template: true
    number_of_shards: 1
    number_of_replicas: 1
```