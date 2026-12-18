# Package text

What the text of a package holds: its README, its skills and their
references. Its readers are whoever writes or changes that text, and every
reviewer of it. `.agents/rules/conformance.md` owns where files sit, and
`.agents/rules/claims.md` owns what a sentence about a client may rest on.
This file owns the words inside a package.

A package is read in three places that this repository does not control. An
agent loads a skill and acts on it. A catalogue shows the README and the
files as they are. A catalogue's automatic check reads every file for
commands and addresses. Each rule below serves one of the three.

## Every file of a package

These hold for the README, for `SKILL.md` and for every reference.

- **The package stands alone.** No text names another package, a skill of
  another package, this marketplace or a page of this repository. It names
  no part of this repository's machinery either, such as a build, the builder
  or CI. A client installs one package, and a catalogue shows it without its
  neighbours, so a name that points outside reaches nothing.
- **No web address and no link.** A source, a tool or a standard is named in
  words. A file of the same skill is named by its path in backticks, with no
  link syntax. An address stands in three places only, and the builder writes
  each: the link fields of the Agent Plugins manifest, the author's address
  in a bundle's Claude manifest, and the package's `LICENSE`, where a
  hand-written `src/<name>/NOTICE` names material quoted under another license
  with the address that license asks for. No other text names the `LICENSE`.
  The Anthropic directory refuses an update that changes the text of a live
  plugin while a file of its bundle holds an address. It also refuses a
  version whose author differs from the live one, so the author's address
  stays. `docs/clients.md`, "Anthropic plugin directory", records what its
  findings named.
- **No fenced block and no command.** A layout, a template or an example is a
  list, a table or a block quote. A diagram is written as sentences. The same
  check refuses a fenced block.
- **No HTML comment and no hidden text.** A build carries no region marker and
  no generator's marker. A placeholder stands in backticks or in parentheses,
  because a bare word in angle brackets is read as HTML. A catalogue can drop
  raw HTML, and a directory policy can require that guidance be readable by a
  person.
- **A sentence stands without what was removed.** When a link, a block or a
  name leaves, read the whole file again. A sentence whose only job was to
  point there is deleted, not kept as plain words.
- **The present tense, and no history.** No date of a run, no "as of", no
  record of what was tried, and no incident. A skill holds what to do, not how
  it came to be. Git holds the history. A limit of the evidence is stated as
  what the text rests on, such as "this figure rests on no study", and not as
  the record of a search or as a claim about all published work.
- **No claim the text does not keep.** No comparison with another product, no
  promise of a result, no word that sells. A description states what the
  package does.
- **One name for one thing.** The README, the description and the skill use
  the same word for the same thing.

## README

A README answers a person who decides whether to install the package. A
catalogue shows it as the package's own page.

- It holds these parts, in this order, and no other:
  1. The package name as the title, then the manifest's description. The
     regeneration script fills that paragraph.
  2. **Usage.** What to ask, with one example request as a block quote, and
     what the reply holds.
  3. **What's inside.** Each skill by name with what it does, and what its
     references cover, in words.
  4. **Data and network.** What the package runs, sends, fetches and writes,
     and what following its instructions makes an agent send or write. A
     package that does none of these says so in one sentence.
  5. **Boundaries.** What the method does not decide and where its evidence
     stops.
  6. **License.** The license name.
- It holds at least 40 words outside block quotes. The Anthropic directory
  blocks a shorter README.
- It holds no install step, no help or support part and no word on how to
  contribute. The root README of the repository and its `docs/` hold those once.
- It holds no table of files, no path and no account of how a client loads the
  package. A reader of a listing cannot act on a path, and client behaviour
  belongs to `docs/`.
- It holds no bibliography. It names the main work or works the package rests
  on, by author and title, in "What's inside". The skill's bibliography holds
  the rest.
- It holds no record of evals or of runs.

## Skill

A skill is `SKILL.md` and the files under its own folder.

- **The description is measured, so it changes only with a measurement.** It
  says what the skill does and when to use it, opens with the main use, and
  stays within the Agent Skills limit on its length. A review may name a
  defect in a description. A change to one needs an eval record, because the
  description decides whether a client loads the skill at all.
- **The body is what every run needs.** It stays under 500 lines, with the
  most important instructions first, because a client can keep only the start
  of a skill after it compacts a session. Detail that some runs need goes to a
  reference.
- **A pointer says when.** `SKILL.md` names each reference at the step that
  needs it and says what the file holds. A bare "see the references" is not a
  pointer. A pitfall that an agent would not recognise in time stays in the
  body.
- **A skill reads only its own folder.** Every path starts at the skill's
  root and holds no `..`. A file that two skills of one package need is
  written once under `src/` and built into both. Some clients copy or resolve
  only what lies inside the skill's folder.
- **A skill may name a sibling.** Two skills of one package may hand a case to
  each other by name, in the description and in the body, because the package
  installs both. The hand-over says what to pass on, and what to do when the
  sibling is absent.
- **Steps are instructions.** A step tells the agent what to do, one
  instruction per sentence, with a default and not a menu. A reason follows
  where the agent must judge a case the step did not foresee. Emphasis words
  such as MUST carry no rule.
- **The skill adds what the agent lacks.** A sentence that tells a capable
  agent what it already does is deleted.
- **A statement names its source by author or title, and only one the
  references hold.**

## References

A reference is one of two kinds, and a file is one kind only. Matter is
consulted: definitions, rules, tables and quoted wording. A branch procedure
is followed: the steps of a mode or of a role that only some runs take, such
as a brief for a child agent.

- **One subject per file**, under a file name that says the subject.
- **Every file is named, by `SKILL.md` or by the branch procedure that uses
  it.** `SKILL.md` names a branch procedure where the branch starts. A file of
  matter sends the reader to no other file.
- **A rule stands in one file.** Two references do not carry the same rule.
- **A long reference opens with a list of its sections**, which the
  regeneration script writes. An agent can read only the head of a long file.
- **Matter states and does not argue.** Its entries follow one pattern from
  entry to entry. It holds no step for the agent and no defence of a choice.
  An example illustrates and is marked as one. What the skill adds to its
  sources is marked as the skill's own.
- **A quotation is short and attributed**, to its author and to the chapter,
  section or entry it comes from.

### The bibliography

Each skill that rests on published work has one bibliography file. Its reader
knows the field and can find a work from its name. The reader may be an agent
with or without access to the web.

- **Each source is named so that it can be found.** A book has its author,
  title, edition, publisher and year, and its ISBN where it has one. An
  article has its authors, title, journal, volume, issue, year and pages. A
  text published online has its author, title, the name of the site or
  publisher, and its year where the text gives one. A standard has its body,
  number, title and issue.
- **The entry says which part the skill uses**, by chapter, section, entry or
  page, and what in the skill rests on it.
- **The entry says how much was read where that limits a claim**: the whole
  text, named chapters or the abstract only. Works the skill names and did not
  read stand in their own list.
- **The entry holds no address, no DOI or archive number, no name of a
  repository, no revision, no date of reading and no word on how to obtain the
  work.** The commit that adds or changes an entry says where the work was
  read.
- **An entry earns its place.** A work that supports nothing in the skill has
  no entry.
