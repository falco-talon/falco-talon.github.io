---
title: Contribution Guidelines
weight: 10
description: How to contribute to Falco Talon and to this documentation
---

Falco Talon is an open source project of the [Falco](https://falco.org) ecosystem. Contributions are welcome, whether they fix a typo on this site or add a new actionner.

Two repositories are involved:

| Repository | Holds |
| --- | --- |
| [falcosecurity/falco-talon](https://github.com/falcosecurity/falco-talon) | the engine, the actionners, the notifiers and the outputs |
| [falco-talon/falco-talon.github.io](https://github.com/falco-talon/falco-talon.github.io) | this documentation site |

All submissions, including those from maintainers, go through a pull request and a review. See [GitHub Help](https://docs.github.com/en/pull-requests) if you are new to the workflow.

## Contributing to the documentation

### Fixing a page you are reading

Every page has a **Edit this page** link in the top right corner. It opens the Markdown source on GitHub, in edit mode, and GitHub handles the fork and the branch for you. This is the shortest path for a typo, a broken link or a missing sentence.

The **Create documentation issue** link next to it opens an issue pre-filled with the page you were reading, which is the right move when you spot a problem but are not sure how to fix it.

### Working locally

The site is built with [Hugo](https://gohugo.io/) and the [Docsy](https://www.docsy.dev/) theme. Everything, including the pinned Hugo version, is installed by npm:

```shell
git clone https://github.com/falco-talon/falco-talon.github.io.git
cd falco-talon.github.io
npm run install:safe
npm run serve
```

The site is then served on http://localhost:1313/ and reloads as you edit. The theme is a Hugo module, so there is no git submodule to initialise.

A few conventions:

* The pages live under `content/en/`, in Markdown.
* Diagrams are SVG files under `assets/diagrams/`, inlined with `{{%/* diagram src="name.svg" */%}}`. They take their colors from CSS variables so they follow the light and dark modes; use the existing classes (`d-box`, `d-label`, `d-arrow`, and so on) rather than hard-coded colors.
* When you document a setting, a parameter or a default value, check it against the code of the [latest release](https://github.com/falcosecurity/falco-talon/releases) rather than the `main` branch, which may describe unreleased behaviour.

## Contributing to Falco Talon itself

Issues and pull requests belong to [falcosecurity/falco-talon](https://github.com/falcosecurity/falco-talon). Good first contributions are usually a new actionner, a new notifier or a new output, since they all follow the same interface as the existing ones: look at `actionners/kubernetes/label` for a simple, complete example.

Commits must be signed off, as required by the [Developer Certificate of Origin](https://github.com/falcosecurity/.github/blob/main/CONTRIBUTING.md) of the Falco projects:

```shell
git commit -s -m "your message"
```

## Getting in touch

* The `#falco` channel on the [Kubernetes Slack](https://kubernetes.slack.com/messages/falco).
* The [issues](https://github.com/falcosecurity/falco-talon/issues) of the project, for bugs and feature requests.
