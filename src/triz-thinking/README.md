# triz-thinking

<!-- description:start -->

Resolves software trade-offs with TRIZ: the contradiction matrix and 40 inventive principles, the separation principles, and ARIZ-85C walked part by part.

<!-- description:end -->

## Usage

Describe the trade-off in your own words:

> A longer cache lifetime takes load off the database but serves stale reads.
> Find a way out that is not a compromise.

The `contradiction` skill reads your code and history when the session has
them. It states the contradiction and the ideal final result, separates the
opposite properties, maps the trade-off to two or three pairs of Altshuller's
39 parameters, reads each pair's cell of the contradiction matrix, and writes
what each principle in the cell would mean in your system. The reply leads
with the strongest direction, then gives up to four numbered directions, each
a change to a named part of your system with the new trade-off it brings.

A problem that has outlasted earlier fixes, or whose tensions feed each
other, goes to the `ariz` skill. It walks ARIZ-85C: Parts 1 to 3 compactly in
the first reply, then directions from Parts 4 and 5, with assumed facts
marked. It also checks the direction it recommends, and walks Parts 8 and 9
only when you ask. When a case belongs to the other skill, a skill passes on
what it has, or finishes alone and says what stays open.

## What's inside

Two skills.

- `contradiction` resolves a trade-off between two requirements with the
  classic matrix. Its references hold the 39 parameters and the 40 principles,
  each with a reading for software and, for principles, the analogy of Rea or
  Fulbright where one exists; the classic matrix cell by cell, with the record
  of how its disputed cells were settled; and the separation principles.
- `ariz` walks a hard problem through ARIZ-85C. Its reference holds the nine
  parts and forty steps, with the formulas quoted and a software reading
  beside them. It also holds the 40 principles and the separation principles.

Both skills carry a bibliography. The matrix and the principles follow
Altshuller, «Алгоритм изобретения» (The Algorithm of Invention, 1973). The
separations and the 1979 wording of some principles come from his «Творчество
как точная наука» (Creativity as an Exact Science, 1979). ARIZ-85C is his
algorithm of 1985.

## Data and network

Following either skill makes an agent read what the session already holds,
such as code, history, logs, tests and documents, and the skill's own
reference files. Following `ariz` adds a check of the recommended direction,
and its step 7.3 compares the novelty of that direction with published
designs. An agent with web access searches for them. Neither skill writes a
file or sends a message. Text the user asks for, such as a ticket comment or a
letter, is drafted in the reply and not sent.

## Boundaries

- The matrix, the principles and ARIZ give directions, not guarantees. Your
  knowledge of your system decides which direction survives.
- A problem with no trade-off in it is not a TRIZ problem.
- The software readings of the parameters and principles are this package's
  own, except the analogies marked with their author. They rest on no
  published mapping of the parameters or of the 76 standard solutions to
  software, and on no study of the classic matrix on software problems. The
  package carries ARIZ-85C's table of typical transformations, not the
  standard solutions, the earlier solved problems or the pointer to physical
  effects.
- The matrix was settled by majority from several public transcriptions. The
  1973 print was not read, so the disputed cells rest on the transcriptions.
  No legal source was read for the public-domain status of the matrix.

## License

MIT.
