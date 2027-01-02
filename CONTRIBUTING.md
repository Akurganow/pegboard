# Contributing

Issues and pull requests are welcome.

## File an issue

Open an issue with one of the forms:

- **Install problem**: a plugin fails to install, enable or load in a client.
- **Bug**: a plugin loads but does the wrong thing.
- **New package**: you propose a plugin for this marketplace.

Report a vulnerability privately, as [SECURITY.md](SECURITY.md) describes.
[SUPPORT.md](SUPPORT.md) says where to ask a question.

## Write commits

Commits follow [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/). The type sets the next version:

- `fix:` marks a bug fix and releases a patch version.
- `feat:` marks a new feature and releases a minor version.
- `feat!:`, `fix!:` or a `BREAKING CHANGE:` footer marks a breaking change and releases a major version from 1.0.0 up.

cocogitto versions each package from the commits that touched its source,
`src/<name>/`, or its builds, `bundles/<name>/` and `plugins/<name>/`. It
writes that package's `CHANGELOG.md`.

Only the release commits a build. It runs the builder on `main` and commits
what changed, and that commit releases a patch version of each package whose
build changed. So a commit of any type that changes a package's shipped text
releases that package, and so does a change to the builder that changes its
output.

cocogitto never bumps a package below 1.0.0 to 1.0.0, even for a breaking
change. Below 1.0.0 the type alone sets the version: `feat!:` releases a
minor version and `fix!:` a patch version.

Put the package name in the scope, as in `fix(triz-thinking): correct one matrix cell`.
Renaming a skill breaks its users, so it takes `!`, as in
`feat(triz-thinking)!: rename the skill`. Use `docs:`, `ci:` or `chore:` for changes
outside a package's source.

Pull requests merge with a merge commit, so each commit reaches `main` as
written. CI refuses a pull request with a non-conventional commit that touches
`src/`, because the release would skip that commit. It also refuses a commit
that changes `bundles/`, `plugins/` or a catalogue, because the release writes
them. The `commits` job in [`commits.yml`](.github/workflows/commits.yml) runs
both checks.

Never edit `version` in a `source.json` or in a manifest, and never edit a
package's `CHANGELOG.md`. [`release.yml`](.github/workflows/release.yml) writes
the version and the changelog when it releases a package, and runs the builder
so that every manifest carries the new version.

## Read the layout

```
src/<name>/                       the hand-written source; no client reads it
  source.json                     name, version, description and the other metadata
  icon.svg                        the listing icon's source, uploaded in the directory portal
  README.md                       what the plugin does and how to use it
  NOTICE                          optional: material quoted under another license, appended to the built LICENSE
  CHANGELOG.md                    written by the release
  skills/<skill>/SKILL.md         a skill, Agent Skills format
  skills/<skill>/references/      files the skill reads when a step needs them
  shared/                         files that every skill of the package reads, copied into each
src/prose-discipline/rules/       the full rules, with the marked short form the hooks print
src/distilled-research/rules/     the source rules, copied into both of its skills
bundles/<name>/                   generated; one tree with a manifest folder per client
  .claude-plugin/plugin.json      Claude Code, and OpenClaw when no Codex manifest exists
  .codex-plugin/plugin.json       Codex, and OpenClaw
  .cursor-plugin/plugin.json      Cursor
  hooks/, rules/                  prose-discipline only: two hooks files and the .mdc rule
plugins/<name>/                   generated; the Agent Plugins 1.0.0 package
  plugin.json                     manifest with the canonical $schema
  README.md, LICENSE, skills/     copies of the source and the root LICENSE
.claude-plugin/marketplace.json   generated catalogue, read by Claude Code and OpenClaw
.agents/plugins/marketplace.json  generated catalogue, read by Codex
.omp-plugin/marketplace.json      generated catalogue, read by Oh-My-Pi
.cursor-plugin/marketplace.json   generated catalogue, read by Cursor
tools/build.sh                    writes bundles/, plugins/ and the catalogues from src/
tools/regenerate.sh               fills the regions and tables of contents of hand-written files
tools/regions.sh                  region helpers both scripts source
tools/check-conformance.py        the conformance check
tools/evals.py                    the post-release evals runner, with selftest and validate
tools/evals-fixtures/             event streams recorded from the clients, for the selftest
tools/templates/                  sources of generated text
tools/source.schema.json          schema of source.json
tools/schemas/                    vendored Agent Plugins manifest schema
tools/package.json                pins doctoc for tools/regenerate.sh
tools/package-lock.json           pins doctoc's dependency tree
docs/clients.md                   how each client loads a package
docs/design.md                    why the repository is built this way
docs/banner.svg                   the README banner, written by scripts/compose-banner.py
docs/banner/                      the banner's parts and layout, and how to add a tool
scripts/compose-banner.py         writes docs/banner.svg; no check or workflow runs it
evals/<name>/<skill>/             prompts and Jev questions for one skill's evals
cog.toml                          release configuration, one entry per package
.github/                          CI workflows and issue forms
```

## Run the checks

CI runs these checks on a pull request that changes a path they read. Run them
before you push.

### Edit the source, then regenerate

Edit `src/` only. `bundles/`, `plugins/`, the four catalogues and the
generated regions come from it. Never edit one by hand, because
the next run rewrites it.

[`tools/regenerate.sh`](tools/regenerate.sh) fills the regions and tables of
contents inside the hand-written files:

```
bash tools/regenerate.sh
```

Commit what it changes with the change that produced it. CI runs the script
and fails when a hand-written file then differs from the commit.

[`tools/build.sh`](tools/build.sh) writes the builds and the catalogues. The
checks below read them, so build before you run a check:

```
bash tools/build.sh
```

Never commit what the builder writes. The release runs it on `main` and
commits the result, and CI refuses a pull request commit that changes
`bundles/`, `plugins/` or a catalogue. These two commands put the released
copies back and remove the files a local build added:

```
git restore bundles plugins .claude-plugin .agents/plugins .omp-plugin .cursor-plugin
git clean -fdq bundles plugins
```

The regeneration script needs `jq`, Node.js with `npm`, and `shasum` or
`sha256sum`. It installs doctoc from `tools/package-lock.json` when
`tools/node_modules` does not match it. That install needs the npm registry.
The builder needs `jq` and POSIX tools.

Each package's listing icon is `src/<name>/icon.svg`, and no build ships it.
To change the listing icon, render the SVG with
`resvg -w 1024 -h 1024 src/<name>/icon.svg icon.png` and upload `icon.png` on
the submission's Listing page (Icon → Replace).
The icons follow the plugin list of claude.ai: one everyday object, outline
only, a `#969696` line of width 1.56 on a 24-unit grid with 2 units of padding,
scaled into the centre 26 units of a 48-unit `#0b0b0b` tile with radius 8.
Copy the frame of an existing `icon.svg` and draw only the object.

The builder writes these, from `src/<name>/source.json`, the other files of
`src/<name>/` and `tools/templates/marketplace.json`:

- `bundles/<name>/`, with a manifest folder for Claude Code, Codex and Cursor
- `plugins/<name>/`, the Agent Plugins package
- `.claude-plugin/marketplace.json`, `.agents/plugins/marketplace.json`,
  `.omp-plugin/marketplace.json` and `.cursor-plugin/marketplace.json`

For `prose-discipline`, it also writes the two hooks files and the `.mdc` rule
into the bundle. It refuses a short form of the rules that breaks a limit, and
the message names the limit.
[About this repository's design](docs/design.md#no-hook-blocks-the-agent)
gives the reasons.

A generated region sits between two comments, `<!-- <region>:start -->` and
`<!-- <region>:end -->`. A table of contents sits between doctoc's
`START doctoc` and `END doctoc` comments. Never edit inside either pair.
The builder leaves both kinds of comment out of the Markdown it copies into a
build, and writes each entry of a table of contents as its title alone.

### Run the conformance check

`tools/check-conformance.py` checks the parts of Agent Plugins 1.0.0 that this
repository controls. It validates each `plugins/<name>/plugin.json` against the
vendored schema in `tools/schemas/`, and each `src/<name>/source.json` against
`tools/source.schema.json`. It also checks what a schema cannot express:

- where files sit
- where paths resolve
- what skill front matter says
- that no symlink sits under `bundles/` or `plugins/`

CI runs it on every push to `main`, and on a pull request that changes a path
it reads, as [`conformance.yml`](.github/workflows/conformance.yml) defines.

The check needs the Python packages `jsonschema` and `pyyaml`. Install the
versions that [`conformance.yml`](.github/workflows/conformance.yml) pins,
then run:

```
python3 tools/check-conformance.py
```

It must exit 0.

### Run the evals selftest and folder check

The selftest of [`tools/evals.py`](tools/evals.py) needs only Python:

```
python3 tools/evals.py selftest
```

It calls no model. The evals themselves run in CI after a release, as
[About this repository's design](docs/design.md) describes.

The `validate` subcommand checks every `evals/<package>/<skill>/` folder. Each
folder needs its skill's `SKILL.md`, and its files must load. It needs the
Python package `pyyaml`, in the version that
[`conformance.yml`](.github/workflows/conformance.yml) pins:

```
python3 tools/evals.py validate
```

It must exit 0. CI runs it in the `check` job.

### Validate with Claude Code

With Claude Code installed, validate each bundle you built and the Claude
catalogue:

```
claude plugin validate --strict bundles/<name>
claude plugin validate --strict .claude-plugin/marketplace.json
claude plugin validate --profile directory bundles/<name>
```

`--strict` fails on a warning, such as an unknown manifest field. The directory
profile runs some of the checks the Anthropic plugin directory applies before
it accepts a submission, and an older Claude Code has no `--profile` option. The
directory's own Validate blocks files that the profile passes
([Anthropic plugin directory](docs/clients.md#anthropic-plugin-directory)). CI fails on any
finding of that profile except `ICON_MISSING`, which the bundles raise by design:
they ship no image, and the listing icon is uploaded in the portal. CI also runs
the Agent Skills and Hermes validators on `plugins/<name>`. It installs every
package into each client that
[`integration.yml`](.github/workflows/integration.yml) lists.

Each of those jobs restores its client from a cache whose key holds the pin in
`.github/clients.json`, and the job's "Read the client's pin" step prints the
key. A cache is never overwritten under its key, so a client that a runner
image update breaks fails on every run until the pin changes. Delete that
cache, then rerun the job:

```
gh cache delete <key>
```

## Propose a new package

1. Open a **New package** issue before you write the package.
2. Once a maintainer accepts the proposal, open a pull request that adds `src/<name>/`.
3. Follow the shape of an existing package, such as `src/triz-thinking/`.
4. Write `source.json` with the nine fields that `tools/source.schema.json` requires, and no other.
5. Make its `description` one sentence of at most 250 characters and 25 words.
6. Set its `category` to the category of the closest package.
7. Write `README.md` with the parts that `.agents/rules/package-text.md` names, in their order.
8. Draw `icon.svg` as described in [Run the checks](#run-the-checks), and get the maintainer's approval of it.
9. Put each skill in `skills/<skill>/SKILL.md` with `license: MIT` in its front matter.
10. Add the package to the `[monorepo.packages]` table in `cog.toml`, with the `include` globs of the other entries.
11. For each skill, write `evals/<name>/<skill>/cases.yaml` and `rubric.yaml` by [these rules](#write-a-skills-evals-cases).
12. Run `bash tools/regenerate.sh`, then the checks above, and commit the source without the builds.
13. After the merge, the release run stops, because the package has no seed tag. A maintainer pushes the seed tag `<name>--v<version>` at the merge commit and runs that run again. It writes the package's builds and releases the package one patch above the seed. Until then the plugin table of the root README links to a build that `main` does not hold.

A renamed package needs a seed tag too, carrying the version the package held
under its old name. The maintainer pushes it on the last commit before the
rename's pull request, so the release counts the rename's breaking commit.

The text of a package follows `.agents/rules/package-text.md`.

The seed tag carries the version in the package's `source.json`.
[`release.yml`](.github/workflows/release.yml) refuses to release any package
while a `cog.toml` package has no such tag reachable from `main`.

Name each skill so that it stays distinct without the plugin name. Never
repeat the plugin name in it. Oh-My-Pi shows the bare skill name and
renames a later, different skill with the same name.

### Write a skill's evals cases

A skill's folder holds `cases.yaml` and `rubric.yaml`, and may hold
`held-out.yaml` and `calibration.json`:

- `cases.yaml` has a `positive` list and a `near_miss` list. Each list has at
  least one entry, and each entry has an `id` and a `prompt`.
- `cases.yaml` may also have `always_on`, a list of the clients that get the
  skill's rules in every session without loading the skill. A comment beside
  it names each client's route and its source. For those clients the summary
  shows `trigger_hit` and `compliance` as `n/a`.
- `held-out.yaml` is optional. It has a `held_out` map with a `positive` list
  and a `near_miss` list of five entries each, in the same shape. They run
  with the package on the first repeat only and are not graded. Write them
  once, from the method's own sources. Do not read them while editing a
  description, and do not change them in a commit that changes one: their
  load count checks the description on prompts it was not tuned on.
- `rubric.yaml` has a `questions` map from a question id to one statement,
  or to an `instructions` statement with optional `criteria` and `cases`.
  `criteria` holds a quoted `"true"` and `"false"`, each saying what that
  answer means. `cases` lists the ids of the positive prompts the question
  applies to. A question without `cases` applies to every positive prompt.

The Agent Skills guide sets the shape of a trigger test. These rules follow
the guide, add this repository's own, and apply to every skill:

- **Positive prompts** cover every situation the skill's `description` lists
  at least once. One prompt may cover several.
- **Near-miss prompts** cover every skip clause of the `description` and
  every neighbour skill it names.
- **No two prompts** test the same clause on the same axis. Every positive
  prompt runs three times per client with the package on each release that
  changes the package, so a duplicate adds that cost and no clause.
- **Positive prompts** vary along four axes. Phrasing runs from formal to
  casual, with an occasional typo. Explicitness runs from naming the domain to
  describing only the need. Detail runs from terse to context-heavy.
  Complexity runs from a single step to a task buried in a larger one.
- **The most useful positive prompts** are those where the skill would help
  but the query does not make the connection obvious.
- **Near-miss prompts** share keywords or concepts with the skill but need
  something different. A prompt with no overlap tests nothing and does not
  belong.
- **Realism.** The guide asks for file paths, personal context, specific
  details and casual language.
- **Self-contained.** Each session starts in an empty directory. A prompt
  carries the code, text or situation it asks about in its own body.
- **The result in the reply.** A prompt asks for its result in the reply, never
  in a file, because Jev grades only the final message.
- **Neutral.** A prompt never names the skill, its package or the text the
  skill rests on, because a user who names them needs no trigger. It shares
  no example with the skill's files, because an answer could copy it.
- **Ids** are short kebab-case names of what the prompt asks. They stay unique
  across both lists.

Jev grades each positive answer on the questions that apply to its prompt. The
"One step" rule below rests on the failure modes that TypeSafe documents for
Jev. The reasons for the other rules are in
[About this repository's design](docs/design.md#behavioural-evals-run-after-each-release).

- **One question per expected finding:** the point a right answer to that
  prompt must reach, with the prompt in `cases`. Where several answers are
  right, state a property all of them have. Add at most three questions about
  form, from `SKILL.md`, unless form is what the skill delivers.
- **`cases` for a rule of one form.** A question about one artifact form, such
  as a review comment or a PR description, names in `cases` the prompts that
  write it.
- **Labelled answers before a question is merged.** Label the latest
  release's recorded answers to the prompts in the question's `cases`, with
  and without the package, by reading: yes or no, with the sentence that
  decides it. Two readers label each answer without seeing Jev's score, and
  an answer they disagree on is unsettled. Jev errs on an answer when it scores
  above 0.7 against a no or below 0.3 against a yes, and a score between 0.3
  and 0.7 leaves the answer unsettled. Keep the question unless the 95% Wilson
  interval of the share of answers Jev errs on lies wholly above the interval
  of the share the two readers disagree on. Both shares are over every
  labelled answer, and Jev errs only on an answer both readers label the same.
  `calibration.json` records both readings and every score. A question for a
  new prompt is labelled on its first release's answers and fixed in the next
  change. A change of wording repeats the check.
- **A constructed failure for a question every answer passes.** Edit one
  recorded answer so that it breaks the question: insert a sentence that
  breaks a rule of absence, or delete the sentences that meet a rule of
  presence. Keep the question when Jev scores that version below 0.3 and the
  recorded answer above 0.7, because then it can fail.
- **A statement that is true of a right answer**, such as "The answer cites a
  chapter of the book."
- **One step.** Jev answers less reliably through extra levels of indirection
  and does not count reliably. So a question is not conditional ("each finding
  that rests on X ..."), positional ("ends with ..."), a bundle of several
  facts, or a count.
- **Criteria for the case that confuses Jev.** When labelled answers fail on
  something the question does not mean, say in `criteria` what separates the
  two, by the kind of sentence and not by one test answer. Keep criteria only
  where they lower Jev's mean error against the labels on a second set of
  answers as well as the first.
- **`calibration.json` holds the check.** It holds each labelled answer, both
  readings with their evidence, its half of the split where criteria were
  compared, any constructed failure, and Jev's scores. A change to
  `rubric.yaml` redoes the check for the questions it changes and records the
  new `rubric_sha256`.
- **No checks of sentence structure.** A question about semicolons, dashes or
  one thought per sentence stays out, because Jev's answers to such questions
  do not follow the labels.
- **Judged from the answer alone.** A question never compares the answer with
  the request, and never needs knowledge the answer does not contain. When an
  answer may quote the text it checks or cleans, a style question says
  "outside text it quotes".
- **At most eight questions** apply to each positive prompt. Each id is a
  short snake_case name.
