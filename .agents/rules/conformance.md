# Conformance

A package here is installable because it matches a published specification,
not because a particular client happens to accept it. Everything below keeps
that difference visible.

## The check

The check is `tools/check-conformance.py`, and it must exit 0.

It imports `jsonschema`, which validates each `plugins/<name>/plugin.json`
against the schema vendored in `tools/schemas/` and each
`src/<name>/source.json` against `tools/source.schema.json`, and `yaml`,
which reads `SKILL.md` front matter. `.github/workflows/conformance.yml`
installs both and runs this check in CI, so a change that breaks it does
not merge. A schema cannot compare a value with the folder that holds it, so
the check also requires `name` in `source.json` to equal the folder name.
Without that, a catalogue lists `./bundles/<folder>` while the manifest there
installs under another name.

Run it before saying a package conforms; "it looks right" is not a result the
check produced. It reads `plugins/` and `bundles/`, which in a checkout are
those of the last release, so run `bash tools/build.sh` first.

## What the check is allowed to be

Everything the published schema can decide is decided by the published
schema. What is implemented by hand is, for the most part, the rules a JSON
Schema cannot express — where a file sits, what a symlink resolves to, what a
skill's front matter says — and each of those quotes the clause it enforces
beside it. Keep that shape when adding a check: a hand-written rule with no
clause next to it is an opinion that later readers cannot argue with, and it
will outlive whoever had the reason.

Two checks deliberately duplicate the schema, and the exception is the rule's
real shape. `$schema` is a `const` in the schema and the closed field set is
`additionalProperties: false`, yet both are also checked by hand. Not because
the schema is vague about which field broke — break a manifest both ways and
`jsonschema` names them: *"at (root): Additional properties are not allowed
('nonsense' was unexpected)"* and *"at $schema: '…/1.0.0/plugin.schema.json'
was expected"*, the second carrying the expected value as well. Run it before
arguing about it.

What the hand checks add is the **observed** value — the schema reports what
it wanted, never what it found, so its line alone does not say what is in the
file — and the **§5.2 citation**, which those messages have nowhere to carry
and which is this repository's standing rule for a hand-written check. That is
the second of the two reasons stated below, and on its own it is enough to
keep both checks.

The `$schema` one also does something no message can, and this is the part
worth arguing: its identifier is pinned **in the script**, as
`CANONICAL_SCHEMA_ID`, not read out of whichever file is sitting in
`tools/schemas/`. The vendored `const` moves with the copy; that constant does
not, so the two are independent assertions of which version this repository
targets, and the script's `$id` check turns them disagreeing into a failure
instead of a silent retarget.

Nothing outside forces the hand check. The vendored `const` plus `required`
assert the exact `$schema` on their own, so the standing requirement that
the check assert what silently breaks a Hermes install is satisfied whether
or not the hand check exists. Keeping it is right for the reasons above and
for no others.

The checks below are the only code this repository judges packages with. So
"do not complicate the code" here is not "never duplicate the schema". It is:
a hand-written
check either enforces something a JSON Schema cannot express, or it turns a
schema rejection into a message somebody can act on, and it says beside
itself which of the two it is. A duplicate with neither reason is the one to
delete.

## The vendored schema is a copy, not a source

`tools/schemas/` holds a verbatim copy of the published manifest schema, and
the script authenticates it before using it for anything. Replace the copy
only from the source it came from, and update the recorded provenance in the
same change. It is never edited to make a check agree with a package — that
inverts the whole arrangement: the package is what bends. How the
authentication works is the script's business and is documented there; this
rule only says that it happens and that the schema does not bend.

## Package shape

The rules that decide whether a client loads a package at all:

- `src/<name>/` is the hand-written source of a package, and no client reads
  it. A file under `src/<name>/shared/` is copied into each skill of the
  package at the same path. `tools/build.sh` writes two builds from it. Only
  the release commits them: `.github/workflows/release.yml` runs the builder
  on `main`. A build is never edited by hand and never committed in a pull
  request, and CI refuses a commit that changes one. `conformance.yml` and
  `integration.yml` run the builder before they read a build.
- `plugins/<name>/` is the Agent Plugins 1.0.0 package. Its manifest is a
  real file at the plugin root, beside `README.md`, `LICENSE` and `skills/`.
  No vendor discovery path and no other manifest sits in it. §5.1 says: "No
  other file can replace, supplement, or override the core fields in root
  `plugin.json`."
- `bundles/<name>/` is one tree with a manifest folder per client:
  `.claude-plugin/`, `.codex-plugin/` and `.cursor-plugin/`. It has no root
  `plugin.json`, and that is why the second build exists. Codex looks for a
  root manifest in the Agent Plugins format before any manifest folder, and
  loads for a package in that format only the hooks its root manifest
  declares. The bundle declares prose-discipline's hooks in the Codex
  manifest, so it holds no root manifest. A `hooks` entry
  declared in the Codex manifest replaces the default `hooks/hooks.json`.
  Codex therefore reads its own hooks file and never the one Claude Code
  reads.
- No symlink exists under `bundles/` or `plugins/`, and the check fails on
  one. Git for Windows disables symbolic links by default. With them off,
  git checks a link out as a plain file holding the link text. Claude Code
  documents one manifest location, `.claude-plugin/plugin.json`, and fails
  on a file that is not JSON. Codex hashes an installed package to decide
  whether the user has approved its hooks, and that hash fails on any entry
  that is neither a regular file nor a directory. Codex's loader also
  rejects a symlinked root manifest outright.
- Every package path resolves inside that package's root (§4.1). The
  failure boundary is graded: a root `plugin.json` outside it rejects the
  plugin, while a `SKILL.md` outside it only skips that skill (§7.1) — the
  package still installs without it. §7.1's "SHOULD report" is written about
  a skill that fails the Agent Skills specification; whether a client also
  announces a containment skip is not something the spec settles.
- Skills are discovered from the fixed `skills/` location (§6.1), immediate
  children only, each with a `SKILL.md` that resolves to a regular file; no
  deeper search. The name in the front matter must equal the directory name
  — that one is the [Agent Skills
  specification](https://agentskills.io/specification), which §7.1 defers to
  for the format.
- An absent fixed location is not an error (§6.2). A package with no skills
  is a valid package. A location present but of the wrong kind is different:
  that component type is invalid.

## Versions

Every package is released by `.github/workflows/release.yml`, which runs
cocogitto. It writes `version` in `src/<name>/source.json`, then runs the
builder, which copies it into every manifest of both builds. It also writes
`src/<name>/CHANGELOG.md`. **Nobody edits those versions or that changelog
by hand, ever.** Each is a
claim about a released artifact: a hand edit asserts a version no release
produced, and the next release overwrites it without noticing.
cocogitto counts `src/<name>/`, `bundles/<name>/**` and `plugins/<name>/**`
toward a package's release. Before the bump, the release commits the builds
that changed, so a package whose build changed is released, whatever the type
of the commit that changed it.
**No catalogue carries a version at all**: `.claude-plugin/marketplace.json`,
`.agents/plugins/marketplace.json`, `.omp-plugin/marketplace.json` and
`.cursor-plugin/marketplace.json` have no top-level `version`, none under
`metadata`, and no `version` in a plugin entry, because a version no machine
writes is a version somebody moves by hand.

## Text only

No executables and no compiled artefacts are stored in the tree. The two
builds are generated text, and prose-discipline's hooks in them are literal
output commands, not scripts. No build ships an image, and `docs/design.md`,
"The listing icon is uploaded, not shipped", records why. Released binaries are
published elsewhere and referenced from here. This repository runs four programs
of its own. The first is its check, `tools/check-conformance.py`. The second is its
regeneration entry point, `tools/regenerate.sh`, which writes every generated
region and table of contents of a hand-written file from its one source. The third is the builder,
`tools/build.sh`, which writes `bundles/`, `plugins/` and the four catalogues
from `src/`. `tools/regions.sh` is not a program: both scripts source it for
their region logic. `.github/workflows/conformance.yml` runs the builder, the
check and the regeneration, and fails when a regenerated region differs from
the committed one. The fourth is the evals runner, `tools/evals.py`,
which `.github/workflows/evals.yml` runs after a release.
`conformance.yml` runs its selftest, which calls no model, and its `validate`
subcommand, which checks that every folder under `evals/` has its skill and
loads.

Text, comments and commit messages are in English. A quotation or an eval
prompt may be in another language.

`scripts/` holds maintainer tools that no check, workflow or catalogue reads.
Its one program, `scripts/compose-banner.py`, writes the README banner,
`docs/banner.svg`, from the parts in `docs/banner/`. A maintainer runs it
after changing a part or the layout; `docs/banner/README.md` says how.

If this file and the things it describes ever disagree — the specification,
the scripts, the workflow — they are right and this file is stale.
