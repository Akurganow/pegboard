# Lead formats

This file holds the formats of the files that the lead of a survey writes itself, and the effect of each verifier verdict.

## origins-index.md

One line per cluster: id, theme, claim, `N`, `M`, `K`, best tier, traced origin ids and untraced source ids. Mark each measured origin with its tier and review status, and copy the `all opinion` mark.

## distillate.md

One row per point. A point is one cluster, except that the two sides of a Contested pair form one point. A row holds the point, grade, `N`, `M`, `K`, best tier, cluster ids, evidence and dissent. An evidence cell holds at most 25 words per origin. The file ends with one `## Caveats` line per theme, copied from the theme files.

## appendix.md

It holds these lists, copied from the files, each entry with its reason: excluded (vet rows with `keep` = `no`, and overflow leads); read (each source with its `read` level); not read (each source with its error code, and each source on the not-read list in `plan.md`); lane gaps (each collector's `## Gaps`).

## Verifier verdicts

Only a survey has an independent verifier. Each verdict applies to the point's row in `distillate.md`.

| Verdict | Effect |
| :-- | :-- |
| supported | The grade stands. |
| lowered | Replace the grade, `N`, `M`, `K` and best tier with the verifier's values. The verifier derives the grade from the grade table, and it is Not established only when `N` = 0. |
| unsupported | The grade is Not established. |

A Contested point keeps its grade on `supported`. On `lowered`, it stays Contested when both positions still rest on different traced origins in the verifier's values, and its claim text narrows. Otherwise the verifier's grade stands for the one position left.
