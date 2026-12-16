# code-complexity

<!-- description:start -->

Reviews a software design for complexity with the red flags and principles of Ousterhout's A Philosophy of Software Design, each finding cited by chapter.

<!-- description:end -->

## Usage

Describe the design, or paste it:

> Review the design of our storage module. Callers must call open, configure
> and start in that order before every read, and three services wrap it.

When the session has the repository, the `red-flags` skill reads the callers
and the change history itself and asks you only for what the code cannot say.
It answers in one reply: a verdict on your question, then findings ranked by
how often each part is touched and what touching it costs. Each finding gives
the place, the flag or principle with its chapter or section, the cause, the
change and what the change costs. At most three questions come at the end.

## What's inside

One skill, `red-flags`, holds the procedure, the fourteen red flags and the sixteen principles with their sections. Its reference texts cover:

- what to look for under each red flag;
- the definition of complexity, its weighting, and the studies on change history;
- depth, the limit of general-purpose modules, and pulling complexity down;
- the criteria for together or apart, errors, design it twice, comments and names;
- where the book takes a side, the other side, and the evidence on TDD and method length;
- where each text was read, its kind and date, and what was not read.

The package carries instructions and reference text only and needs no network access.

The book is under copyright. The bibliography records the author's published
extract of the second edition and two public translation repositories that
carry the English, each named by commit, and no bought copy of either edition.
Chapter quotations are a few sentences at most.

## Boundaries

- The review weighs one quality: complexity in the book's sense.
- For method length, comments and test-driven development, a finding carries
  Robert Martin's reply from his written discussion with Ousterhout. The
  book's other positions carry no reply, because the reference on the book's
  positions quotes no text of the other side for them.
- The weights come from version history when the repository is at hand. The
  skill says this is its proxy for the book's time spent, and the reference on
  complexity records that no study read tests change frequency times
  complexity as a ranking.
- A trade-off between two measured qualities belongs to the `contradiction`
  skill of [triz-thinking](https://github.com/Akurganow/pegboard/tree/main/plugins/triz-thinking). Many symptoms with
  one unclear cause belong to `root-cause` in
  [toc-thinking](https://github.com/Akurganow/pegboard/tree/main/plugins/toc-thinking). What a reader cannot hold
  in their head belongs to `extraneous` in
  [cognitive-load](https://github.com/Akurganow/pegboard/tree/main/plugins/cognitive-load). The skill offers a hand-over
  only to a skill available in the session.

## License

MIT. Each build of the plugin carries a copy of the license.

## Help

See [Support](https://github.com/Akurganow/pegboard/blob/main/SUPPORT.md) for questions and defects. [Get a plugin](https://github.com/Akurganow/pegboard/blob/main/docs/get-a-plugin.md) gives the steps for each client. [pegboard](https://github.com/Akurganow/pegboard#plugins) lists the other packages.
