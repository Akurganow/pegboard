# code-complexity

<!-- description:start -->

Reviews a software design for complexity with the red flags and principles of Ousterhout's A Philosophy of Software Design, each finding cited by chapter.

<!-- description:end -->

## Usage

Describe the design, or paste it, and say what to judge: an abstraction, a
split or merge, error handling, a name, or which cleanup comes first.

> Review the design of our storage module. Callers must call open, configure
> and start in that order before every read, and three services wrap it.

When the session has the repository, the `red-flags` skill reads the callers
and the change history itself and asks you only for what the code cannot say.
It answers in one reply: a verdict on your question, then findings ranked by
how often each part is touched and what touching it costs. Each finding gives
the place, the flag or principle with its chapter or section, the cause, the
change and what the change costs. At most three questions come at the end.

## What's inside

One skill, `red-flags`, reviews a design against the fourteen red flags and
the sixteen principles of John Ousterhout's *A Philosophy of Software Design*,
with their sections. Its references cover:

- what to look for in code under each red flag;
- the book's definition of complexity, its weighting by time spent, and the
  studies on change history;
- depth, the limit of general-purpose modules, and pulling complexity down;
- the criteria for together or apart, errors, design it twice, comments and
  names;
- where the book takes a side, what the other side says, and the evidence on
  test-driven development and method length;
- the bibliography: the part of each work used, and how much was read.

## Data and network

The package carries instructions and reference text only. It runs no program,
fetches nothing and writes no file. Following the skill, an agent reads the
code, tests, documents and change history of the session, which in practice
means running version-control commands that read history. It sends nothing.

## Boundaries

- The review weighs one quality: complexity in the book's sense. It does not
  resolve a trade-off between two measured qualities, trace many symptoms to
  one cause, or measure how much a reader can hold in mind at once.
- For method length, comments and test-driven development, a finding carries
  Robert Martin's reply from his written discussion with Ousterhout, "A
  Philosophy of Software Design vs Clean Code". The book's other positions are
  reported as the book's alone, because no reply to them was read.
- The weights come from change history when the repository is at hand. That
  history stands in for the book's time spent, and the ranking by change
  frequency times complexity rests on no study.
- The book is under copyright, so the references quote a few sentences at most.

## License

MIT.
