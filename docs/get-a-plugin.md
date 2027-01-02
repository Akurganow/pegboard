# Get a plugin

Read [Trust](../README.md#trust) before you install, and replace `<name>` in a command with a name from [Plugins](../README.md#plugins).

| Client | Install | What it reads |
| :-- | :-- | :-- |
| Claude Code | [steps](#claude-code) | [notes](clients.md#claude-code) |
| Codex | [steps](#codex) | [notes](clients.md#codex) |
| Oh-My-Pi | [steps](#oh-my-pi) | [notes](clients.md#oh-my-pi) |
| Hermes | [steps](#hermes) | [notes](clients.md#hermes) |
| Cursor | [steps](#cursor) | [notes](clients.md#cursor) |
| OpenClaw | [steps](#openclaw) | [notes](clients.md#openclaw) |
| Kiro | [steps](#kiro) | [notes](clients.md#kiro) |

## Claude Code

```
/plugin marketplace add Akurganow/pegboard
/plugin install <name>@pegboard
```

CI installs it on Ubuntu, macOS and Windows.

## Codex

```
codex plugin marketplace add Akurganow/pegboard --ref main
codex plugin add <name>@pegboard
```

CI installs it on Ubuntu, macOS and Windows.

Codex shows the model each skill's name without its description, so a skill here loads on fewer requests than its description covers.
To show the descriptions, set `omit_skill_descriptions = false` under `[features]` in `~/.codex/config.toml` and restart Codex.
Or type `$` to pick a skill yourself.

A package that carries hooks, such as `prose-discipline`, runs them in Codex only after you review and trust them.
Codex asks again after each release, because a release changes the installed package.

## Oh-My-Pi

```
omp plugin marketplace add Akurganow/pegboard
omp plugin install <name>@pegboard
```

CI installs it on Ubuntu, macOS and Windows.

## Hermes

```
hermes plugins install Akurganow/pegboard/plugins/<name> --no-enable
hermes plugins list
hermes plugins enable <name>
```

Keep the `plugins/<name>` suffix: without it Hermes copies the whole repository, and its two-level scan finds no package.

CI installs it on Ubuntu and macOS.

Hermes lists each skill of an enabled plugin in its system prompt, and the agent decides when to load it.
To keep `prose-discipline` active in every session, merge these lines into the `skills:` block of `config.yaml`:

<!-- hermes-auto-load:start -->

```yaml
skills:
  auto_load:
    - prose-discipline:house-style
```

<!-- hermes-auto-load:end -->

## Cursor

Cursor's documentation names no command that installs from a repository. It names three routes:

- Public marketplace: open **Customize**, find the plugin, select **Install**. A plugin appears there only after Cursor reviews a submitted repository, and this repository claims no listing.
- Team marketplace, on Teams and Enterprise plans: in **Dashboard**, **Plugins & MCPs**, **Team Marketplaces**, select **Add Marketplace**, then **Import from Repo**, and paste `https://github.com/Akurganow/pegboard`. Developers then install from **Customize**.
- Local: copy `bundles/<name>` to `~/.cursor/plugins/local/<name>`, then restart Cursor or run **Developer: Reload Window**.

CI does not install it.

## OpenClaw

```
openclaw plugins install <name> --marketplace Akurganow/pegboard
```

OpenClaw reads this repository's `.claude-plugin/marketplace.json`. CI does not install it.

## Kiro

No install command is given. Kiro's documentation says Powers follow the Agent Plugins specification, and `plugins/<name>/plugin.json` carries every field the documentation requires. The documentation does not say how Kiro finds several packages in one repository. CI does not install it.

[How each client loads a package](clients.md) lists the facts that differ between clients.
