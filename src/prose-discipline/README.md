# prose-discipline

<!-- description:start -->

An engineering prose standard for agent-written text: short active sentences, plain words, comments that explain why, and labelled review comments.

<!-- description:end -->

## Usage

Where a client applies the always-on rules, the standard governs every reply without a request. To check existing text against it, or to have a text written or shortened by it, ask for it:

> Check this commit message against the house style: "Updated some stuff in auth so it works better now."

The agent reports each finding with its place, the rule and the smallest fix, and does not rewrite the text. Ask it to shorten or rewrite a text and it returns the new text with every fact of the original.

## What's inside

The skill `house-style` holds three things:

- the core rules for sentences, paragraphs, replies, progress updates, final reports, briefs for another agent, unverified claims, vocabulary, code comments and artifact formats;
- the way to use them: read the material first, and ask only for what only the user knows;
- the checking procedure, in which "check" gives findings by severity without a rewrite, and "clean up", "shorten" or "rewrite" gives new text that keeps every fact.

The standard governs replies and progress updates as well as artifacts. Its limits come from ASD-STE100 Simplified Technical English, Issue 9 (2025). The package drops its controlled dictionary and adds rules against choppy text. The skill's bibliography names the other works the rules rest on.

The skill's references cover:

- sentence limits, their sources and the guard against choppy text;
- artifact formats: review comments, commit messages, change descriptions, error messages, agent instructions, progress updates, final reports, briefs and unverified claims;
- code comments;
- vocabulary and the signs of generated text;
- slop pruning;
- before and after examples.

The package also carries the short form of the core rules, which hooks print at session start and at subagent start, and the full rules as an always-applied rule file.

## Data and network

At session start and at subagent start, the hooks run one literal `echo` or `printf` command that prints the short form of the core rules. They read no file, run no script, send nothing, fetch nothing and write nothing. The package adds no MCP servers and no settings files, makes no network requests and needs no credentials.

Following the skill makes an agent read the material it writes about, such as a diff or a log. When the user asks it to fix text in files, it edits those files, and it applies only mechanical fixes unless the user named findings.

## Boundaries

- It governs how text is written and checks no fact.
- It does not judge the design of the code, and it is not a code linter. Behaviour-level checks belong to a linter.
- It never blocks a reply and has no checker script: enforcement is model judgement over rule texts a person can read and argue with.
- Three rules have no published source: the severity words `major`, `minor` and `nit`, the quoted cuts and the verification line of a change description.

## License

MIT.
