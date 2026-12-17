# toc-thinking

<!-- description:start -->

Applies Goldratt's Thinking Processes to software: finds the core problem behind many symptoms, resolves the conflict that sustains it, and plans the change.

<!-- description:end -->

## Usage

Describe symptoms, two requirements that block each other, a change that needs a plan, or a change to
check. The skill starts at the tool that fits the question and stops at the tool that answers it.

> Deploys fail about once a week, the nightly build is flaky, and on-call
> pages keep coming back after every fix. Find the core problem.

The reply is one draft with its assumptions marked. It holds the undesirable effects with their
sources, the if-then links with a predicted effect marked present, absent or not yet checked, and the
core problem, or separate root causes when the branches do not meet. Where the question needs them, it
also holds the cloud with the assumption under each arrow and the injection that removes one, the new
harms the change could cause, and a plan whose steps each name the check that shows the step worked.

## What's inside

One skill, `root-cause`, traces symptoms to the core problem, resolves the conflict that holds it, and
tests and plans the change. It rests on the TOCICO Dictionary and on Dettmer's *The Logical Thinking
Process*. Its references cover:

- the published structure of each tree and of the cloud, and what a root cause is;
- the eight Categories of Legitimate Reservation, with software examples;
- the bibliography, with the works read and the works not read.

## Data and network

The skill reads the code, history, logs, metrics, tests, tickets and documents of the session. It runs
checks such as a command or a query, and it writes the tree to one Markdown file when you accept its
offer. It pauses before an action that spends money, sends private data out, loads a shared system or
cannot be undone. The package sends and fetches nothing itself.

## Boundaries

- It does not replace a profiler, a debugger or a test.
- A present predicted effect raises confidence without proving a link, because a rival cause may
  predict it too.
- A check of a proposed change is a prediction until a staging run, a canary or a release confirms it.
- A root cause marks where the builder stopped asking. The checks test the links, not which facts went
  into the tree.
- With no environment at hand, the skill works only from what you give it.
- The classification, the checks on each link and the software examples are the skill's own, not TOC
  as published. It makes no claim about how effective the Thinking Processes are.

## License

MIT.
