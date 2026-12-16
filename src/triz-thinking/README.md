# triz-thinking

<!-- description:start -->

Resolves software trade-offs with TRIZ: the contradiction matrix and 40 inventive principles, the separation principles, and ARIZ-85C walked part by part.

<!-- description:end -->

## Usage

Describe the trade-off in your own words:

> A longer cache lifetime takes load off the database but serves stale reads.
> Find a way out that is not a compromise.

The `contradiction` skill reads your code and history when the session has
them. It states the contradiction and the ideal final result, maps both sides
to two or three of Altshuller's 39 parameters, reads each pair's cell of the
contradiction matrix, and writes what each principle in the cell would mean
in your system. The reply leads with the strongest direction, stated as a
change to a named part of your system.

A problem that has outlasted earlier fixes, or whose tensions feed each
other, goes to the `ariz` skill. It walks ARIZ-85C: Parts 1 to 3 compactly in
the first reply, then directions from Parts 4 and 5, with assumed facts
marked. A restated technical contradiction goes back to `contradiction`.

## What's inside

Two skills. `contradiction` is the matrix route. Its reference texts hold:

- the 39 parameters, each with a reading for software;
- the 40 principles with a reading for software and, where one exists, the analogy of Rea or Fulbright, which `ariz` reads too;
- the classic matrix as 39 files, one per improving parameter, and a record of where each reading came from;
- where each reference of both skills was read, and what was not read.

`ariz` is the ARIZ-85C walk, for a problem that has outlasted earlier fixes. Its reference text holds the nine parts and forty steps of ARIZ-85C, with the formulas quoted and a software gloss.

The package carries instructions and reference text only and needs no network
access. A lookup reads one file of the matrix.

The matrix is the classic 39-by-39 table with 1,248 non-empty cells, settled
by majority from several public transcriptions. [The Altshuller Foundation's
page](https://www.altshuller.ru/triz/technique2.asp) of the table presents
itself as Appendix 1 of the 1973 edition of «Алгоритм изобретения». The 1973 print was not read.
The matrix's provenance record lists every reading of each disputed cell.

## Boundaries

- The matrix, the principles and ARIZ give directions, not guarantees. Your
  knowledge of your system decides which direction survives.
- A problem with no trade-off in it is not a TRIZ problem. Both skills say so.
- The software readings of the parameters and principles are this package's
  own, except the analogies marked with their author. The bibliography reports
  finding no published mapping of the parameters to software, no study of the
  classic matrix on software problems, and no published software reading of
  the 76 standard solutions. The package carries ARIZ-85C's table of typical
  transformations, not the standard solutions or the pointer to physical
  effects.
- A tangle of symptoms with no trade-off in sight belongs to the `root-cause`
  skill of [toc-thinking](https://github.com/Akurganow/pegboard/tree/main/plugins/toc-thinking).
  Both skills hand over only when it is available in the session.

## License

MIT. Each build of the plugin carries a copy of the license.

## Help

See [Support](https://github.com/Akurganow/pegboard/blob/main/SUPPORT.md) for questions and defects. [Get a plugin](https://github.com/Akurganow/pegboard/blob/main/docs/get-a-plugin.md) gives the steps for each client. [pegboard](https://github.com/Akurganow/pegboard#plugins) lists the other packages.
