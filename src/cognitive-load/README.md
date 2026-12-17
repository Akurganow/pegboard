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
extraneous, matches them to a section of Zakirullin's catalogue where one fits,
and gives the change that removes the extraneous ones, its cost and who pays it.
It asks only what the code cannot say, at the end.

## What's inside

One skill, `extraneous`, sorts what a reader must hold into what the task needs
and what the structure adds, and names the change that removes the second. It
rests on Artem Zakirullin's essay "Cognitive load is what matters" and on
cognitive load theory as Sweller, van Merriënboer and Paas state it in
"Cognitive Architecture and Instructional Design: 20 Years Later". Its references cover:

- the working definitions of the theory with primary citations, and where the theory stops;
- the essay's catalogue, quoted, with the skill's own notes marked;
- Cognitive Complexity, Intrinsic Complexity Points, studies of programmers, and studies of language-model agents as readers of code;
- the works the skill rests on, and whether the full text or only the abstract of each was read.

## Data and network

The package runs nothing and fetches nothing. Following the skill, an agent
reads the code, history, logs and documents of the session and quotes them in
its reply. When the user asks for a number and the agent has a shell, it runs a
complexity tool. It writes no file and sends nothing.

## Boundaries

- Cognitive load theory is a theory of learning, and its effects were shown on instructional material. None of the studies the skill rests on tests them on code, so the skill applies them as analogies and says so.
- The skill's count of what a reader holds is its own trace of a path through the code, not a measurement of a human reader.
- The author of the code judges a newcomer's load poorly, so a diagnosis made for the author does not cover a newcomer.
- The essay gives no study for its figure of about forty minutes of confusion, and the skill sets no threshold of its own.
- The published measures do not see names, vocabulary or the distance between a fact and where it is used.
- One test reader after a change is an anecdote, not a measurement.
- The skill cannot say that the structures it names cost a language-model agent what they cost a newcomer.
- The skill does not judge whether an interface hides enough, weigh load against a measured quality such as speed, or trace many complaints to one cause.

## License

MIT.
