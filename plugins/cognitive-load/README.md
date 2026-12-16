# cognitive-load

<!-- description:start -->

Separates the cognitive load a task needs from the load a code base's structure adds, and names the change that removes the second.

<!-- description:end -->

## Usage

Name the task and the place where readers struggle:

> New hires take weeks to fix their first bug in our billing service.
> Find what makes the code hard to follow.

The `extraneous` skill answers in one reply. When the session holds the code and
its history, it reads them instead of asking, and reports what it had to open
and hold as its own trace of the path. For each place it names the concrete
behaviour a reader has to discover, sorts the elements into intrinsic and
extraneous, matches them to a section of Zakirullin's catalogue, and gives the
change that removes the extraneous ones, its cost and who pays it. It asks only
what the code cannot say, at the end.

## What's inside

One skill, `extraneous`, holds the procedure. Its reference texts cover:

- the working definitions with primary citations, and where the theory stops;
- the essay's catalogue in its own words;
- Cognitive Complexity, Intrinsic Complexity Points, studies of programmers, and studies of language models as readers of code;
- the copy, commit and date each source was read from, and whether the full text or only the abstract was open.

The package carries instructions and reference text only and needs no network
access. The catalogue is Artem Zakirullin's essay "Cognitive load is what
matters", under CC BY 4.0.

## Boundaries

- Cognitive load theory is a theory of learning, and its effects were shown on
  instructional material. The skill applies them to code as analogies and says
  so. Its count of what a reader holds is the skill's own trace of a path
  through the code, not a measurement of a human reader.
- An interface as wide as what it hides, or one change that touches many places,
  belongs to the `red-flags` skill of
  [code-complexity](https://github.com/Akurganow/pegboard/tree/main/plugins/code-complexity).
  A trade-off between two measured qualities belongs to `contradiction` in
  [triz-thinking](https://github.com/Akurganow/pegboard/tree/main/plugins/triz-thinking).
  Many complaints with one unclear cause belong to `root-cause` in
  [toc-thinking](https://github.com/Akurganow/pegboard/tree/main/plugins/toc-thinking).
  The skill hands over only to a skill available in the session.

## License

MIT. Each build of the plugin carries a copy of the license.

## Help

See [Support](https://github.com/Akurganow/pegboard/blob/main/SUPPORT.md) for questions and defects. [Get a plugin](https://github.com/Akurganow/pegboard/blob/main/docs/get-a-plugin.md) gives the steps for each client. [pegboard](https://github.com/Akurganow/pegboard#plugins) lists the other packages.
