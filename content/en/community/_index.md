---
title: Community
description: Where to ask questions, report bugs and contribute
menu: {main: {weight: 40}}
---

{{% blocks/section color="white" %}}

<div class="col-12 col-lg-9 mx-auto">

Falco Talon is developed in the open, inside the [Falco](https://falco.org) community. Everything happens in public.

## Ask a question

The `#falco` channel on the [Kubernetes Slack](https://kubernetes.slack.com/messages/falco) is where the maintainers and the users of the whole Falco ecosystem hang out. It is the right place for "how do I…" and "is this supposed to…" questions.

## Report a bug, request a feature

Open an [issue](https://github.com/falcosecurity/falco-talon/issues) on the repository. A good report says which version of Falco Talon you run, the rule you used and what Falco sent, which you can get from the logs with `print_all_events: true`.

If the problem is on this documentation site, the **Create documentation issue** link at the top right of every page opens an issue already pointing at the page you were reading.

## Contribute

Pull requests are welcome, on the engine as well as on the documentation. The [contribution guidelines](/docs/contribution-guidelines/) cover both, including how to run the site locally and the sign-off required on every commit.

Adding an actionner, a notifier or an output is a well-bounded first contribution: they all implement the same interface, and the existing ones make good templates.

## Follow the project

* [Releases](https://github.com/falcosecurity/falco-talon/releases) of Falco Talon.
* The [Falco blog](https://falco.org/blog/) and [@falco_org](https://x.com/falco_org) for the news of the wider ecosystem.

</div>

{{% /blocks/section %}}
