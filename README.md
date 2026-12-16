# pegboard

<p align="center"><img src="docs/banner.svg" alt="Six tools hanging on a pegboard: an adjustable wrench, a drafting compass, a green reference book, a backpack, a bottle and a spirit level" width="100%"></p>

A toolkit of engineering methods for coding agents, such as design review and root-cause analysis.

[![conformance](https://github.com/Akurganow/pegboard/actions/workflows/conformance.yml/badge.svg)](https://github.com/Akurganow/pegboard/actions/workflows/conformance.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue)](LICENSE)

A plugin here is a package of skills in the [Agent Skills](https://agentskills.io/specification) format that you install into an agent.
[Get a plugin](docs/get-a-plugin.md) covers seven clients: Claude Code, Codex, Oh-My-Pi, Hermes, Cursor, OpenClaw and Kiro.
[docs/design.md](docs/design.md) explains the two builds that serve them.

<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->

- [Plugins](#plugins)
- [Get a plugin](#get-a-plugin)
- [Trust](#trust)
- [Documentation](#documentation)
- [Contributing and support](#contributing-and-support)
- [License](#license)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

## Plugins

Each name links to the plugin's README.

<!-- plugins:start -->

| Plugin | What it does |
| :-- | :-- |
| [code-complexity](plugins/code-complexity/README.md) | Reviews a software design for complexity with the red flags and principles of Ousterhout's A Philosophy of Software Design, each finding cited by chapter. |
| [cognitive-load](plugins/cognitive-load/README.md) | Separates the cognitive load a task needs from the load a code base's structure adds, and names the change that removes the second. |
| [distilled-research](plugins/distilled-research/README.md) | Vets sources, collapses copies to independent origins, and grades each claim by how many independent origins support it. |
| [prose-discipline](plugins/prose-discipline/README.md) | An engineering prose standard for agent-written text: short active sentences, plain words, comments that explain why, and labelled review comments. |
| [toc-thinking](plugins/toc-thinking/README.md) | Applies Goldratt's Thinking Processes to software: finds the core problem behind many symptoms, resolves the conflict that sustains it, and plans the change. |
| [triz-thinking](plugins/triz-thinking/README.md) | Resolves software trade-offs with TRIZ: the contradiction matrix and 40 inventive principles, the separation principles, and ARIZ-85C walked part by part. |

<!-- plugins:end -->

## Get a plugin

Read [Trust](#trust) first, then follow [Get a plugin](docs/get-a-plugin.md) with a name from [Plugins](#plugins).
[docs/clients.md](docs/clients.md) lists the facts that differ between clients.

## Trust

Claude Code's documentation says: "Make sure you trust a plugin before
installing, updating, or using it." It also says a plugin "can execute
arbitrary code on your machine with your user privileges".

Read a plugin's README and files before you install it. `prose-discipline`
runs a shell command from its hooks when a session or a subagent starts, in
clients that run plugin hooks. The command is a literal `echo` or `printf` of
the rules' short form. It reads no file and runs no script, and
`bundles/prose-discipline/hooks/` holds both hooks files. The other plugins
carry instructions and reference text only. The instructions of
`distilled-research` direct an agent to read public pages, run web
searches (words of your question, a source's hostname or title, or its kind
and place) and query public records it chooses, by hostname, name, DOI,
repository path or package name. A
survey writes a run folder, and starts child agents only after you
approve its plan. A fetch tool that follows redirects without showing the target can
reach a host the agent would skip. Its
[README](plugins/distilled-research/README.md) says what a lookup sends.


## Documentation

- [How each client loads a package](docs/clients.md): what each client reads.
- [About this repository's design](docs/design.md): why the builds, the catalogues and the conformance check are shaped as they are.
- [CONTRIBUTING.md](CONTRIBUTING.md#run-the-checks): how to regenerate the builds and run the conformance check.
- [Agent Plugins 1.0.0](https://agent-plugins.org/specification): the specification that `plugins/<name>` follows.

## Contributing and support

Pull requests are welcome. [CONTRIBUTING.md](CONTRIBUTING.md) covers the issue forms, the commit format, the local checks and how to propose a package.
[SUPPORT.md](SUPPORT.md) says where to ask a question or report a defect.
Report a vulnerability privately, as [SECURITY.md](SECURITY.md) describes.

## License

[MIT](LICENSE), © Alexander Kurganov. Each build of a plugin carries a copy
of the license.
