# toc-thinking

<!-- description:start -->

Applies Goldratt's Thinking Processes to software: finds the core problem behind many symptoms, resolves the conflict that sustains it, and plans the change.

<!-- description:end -->

## Usage

List what you observe:

> Deploys fail about once a week, the nightly build is flaky, and on-call
> pages keep coming back after every fix. Find the core problem.

The `root-cause` skill reads the code, history and logs first when the session has them. It builds a
Current Reality Tree from the symptoms down to the root causes, and checks each link that carries the
conclusion by naming an effect that must also exist if the link is true. It then resolves the conflict
that keeps the problem in place with an Evaporating Cloud, tests the fix with a Future Reality Tree and
plans the change with a Prerequisite Tree and a Transition Tree. It answers in one reply, as a draft
with its assumptions marked.

## What's inside

One skill, `root-cause`, holds the procedure. Its reference texts cover:

- the structure of each tree and of the cloud, and what a root cause is;
- the eight Categories of Legitimate Reservation, with software examples;
- the sources and what stays unread.

The package carries instructions and reference text only and needs no network access.

The references rest on the TOCICO Dictionary and on Dettmer's *The Logical Thinking Process*, and
the bibliography names the public copy of each by commit.

## Boundaries

- The skill says which facts it read, which you gave and which it assumed. It does not replace a
  profiler, a debugger or a test.
- A failure often has several root causes, and the skill reports them separately when the branches do
  not meet.
- A cloud that reduces to a trade-off between two measurable parameters belongs to the `contradiction`
  skill of [triz-thinking](https://github.com/Akurganow/pegboard/tree/main/plugins/triz-thinking).
  `root-cause` hands over only when `contradiction` is available in the session.

## License

MIT. Each build of the plugin carries a copy of the license.

## Help

See [Support](https://github.com/Akurganow/pegboard/blob/main/SUPPORT.md) for questions and defects. [Get a plugin](https://github.com/Akurganow/pegboard/blob/main/docs/get-a-plugin.md) gives the steps for each client. [pegboard](https://github.com/Akurganow/pegboard#plugins) lists the other packages.
