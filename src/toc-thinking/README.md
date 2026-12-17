# toc-thinking

<!-- description:start -->

Applies Goldratt's Thinking Processes to software: finds the core problem behind many symptoms, resolves the conflict that sustains it, and plans the change.

<!-- description:end -->

## Usage

Describe symptoms, two sides that want opposite things, a change that needs a plan, or a change to
check. The skill starts at the tool that fits the question and stops at the tool that answers it.

> Deploys fail about once a week, the nightly build is flaky, and on-call
> pages keep coming back after every fix. Find the core problem.

The reply is one draft that marks which facts it read, which you gave and which it assumed. It holds
what the question needs:

- for symptoms, a Current Reality Tree: the undesirable effects with their sources, the if-then links
  with a predicted effect marked present, absent or not yet checked, and the core problem, or separate
  root causes when the branches do not meet;
- for a conflict, an Evaporating Cloud: the assumption under each arrow and the injection, the change
  that removes one;
- for a change to check, a Future Reality Tree: the new harms the change could cause;
- for a plan, a Prerequisite Tree and a Transition Tree: steps that each name the check that shows the
  step worked.

## What's inside

One skill, `root-cause`, traces symptoms to the core problem, resolves the conflict that holds it, and
tests and plans the change. It rests on the TOCICO Dictionary and on Dettmer's *The Logical Thinking
Process*. Its references cover:

- the published structure of each tree and of the cloud, and what a root cause is;
- the eight Categories of Legitimate Reservation, with software examples;
- the bibliography, with how much of each work was read.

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
- The choice of the first tool, the running of each reservation as a check on the system and the
  software examples are the skill's own, not TOC as published.
- The skill rests on the method as published and on no study of its effect. One review calls the body
  of knowledge "largely practice-led", and a survey of its use in software finds work that lacks
  solidity in method and application.

## License

MIT.
