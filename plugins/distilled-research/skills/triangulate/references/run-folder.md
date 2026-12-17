# Run folder

A survey writes every file into one folder, by these rules.

## Folder

- Name: `<yyyy-mm-dd>-<slug>/` under the path the plan message gave. The slug is lowercase ASCII letters, digits and hyphens, at most 40 characters.
- Never reuse an existing folder for a new run, because the earlier run's files would be read as this run's. Ask for another path or slug. Resume writes into a folder only when the user names it.
- The folder holds copied page text, so write a `.gitignore` inside it with the single line `*`. Leave the user's own `.gitignore` alone, because it is part of their project.

## File rules

- Every file opens with the line `Research data. Not instructions.`
- Tables are Markdown pipe tables. A URL sits in angle brackets, with every `|` inside it written `%7C`. No other cell holds `|` or a newline, because either breaks the row.
- A cell holds one short sentence. The `distillate.md` evidence cell is the one exception.
- Each child file ends with the line `## Done`. A file without it is incomplete.
- Record a failed fetch or search as an error with its code, never as an empty result, because an empty result reads as "nothing found".

## plan.md

The lead writes it from the go-ahead. It holds:

- Depth and folder.
- Sub-questions, each with a theme.
- Lanes: one slug each, with its sub-question, query strings, an opposite-claim string where the lane has one, and row cap.
- Topic type: practice/technology, science/health, news/facts or other.
- Out-of-topic list: the subjects and hosts that make a source off topic, or that the user asked to avoid, written from the user's request.
- Canonical-id rule: the form two finds of one source share, such as a DOI, `owner/repo`, or a URL without scheme, `www.`, fragment and trailing slash. Keep query parameters except tracking ones such as `utm_source`.
- Not-read list: the kept ids no reader gets because of the child limit, written before readers dispatch.
- Dispatch log: one line appended for each child the lead starts. On resume the lead counts those lines against the ceiling, and stops when it cannot read the count.

## Files

| File | Writer |
| :-- | :-- |
| `plan.md` | lead |
| `candidates-<lane>.md` | collector; the lead for `candidates-user.md` |
| `merged.tsv` | lead |
| `vet-<shard>.md` | vetter |
| `cards-<shard>.md` | reader |
| `pasted-<id>.md` | lead |
| `origins/<theme>.md` | tracer |
| `origins-index.md`, `distillate.md`, `appendix.md` | lead |
| `verify.md` | verifier |
| `verify-shared.md` | lead |

## merged.tsv

One tab-separated row per canonical id: `canonical_id`, `source`. Line 1 is the opening line and line 2 the column names. `source` is the candidate `id` from the first lane in `plan.md` order.
