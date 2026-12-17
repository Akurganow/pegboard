# distilled-research

<!-- description:start -->

Vets sources, collapses copies to independent origins, and grades each claim by how many independent origins support it.

<!-- description:end -->

## Usage

Ask a research question in your own words, or ask whether named sources can be relied on:

> Is it true that a monorepo helps a team ship faster than many repositories?

The reply opens with a direct answer. A table of points follows. Each row has a grade, the number of independent origins behind the point, the evidence and the strongest dissent. The grades are Established, Probable, Tentative and Not established, and Contested stands outside that ladder.

A small question is answered in the conversation, from about five sources. A larger one gets a short plan first, with the sub-questions, the depth and the folder for the run's files. The agent then waits for your go-ahead, because child tasks cost you money. In a non-interactive session it does not wait and answers in the conversation.

A request to rate sources alone gets one row per source, with the outside record as found and a tier, for up to 15 sources in one reply.

## What's inside

- `triangulate` answers a question from many sources. It traces each source to its origin, collapses copies into independent origins, and grades each claim by the number of independent origins and the tier of the best one. Its references cover the stages of a survey, the three depths with their ceilings on child tasks, the run folder, origins and the grade table, the reply format, and the briefs for the child tasks.
- `vet-sources` rates named sites, papers and repositories as evidence. It looks each source up in open outside records, reads its page once, and gives the record as found with a tier. Its references cover the tiers, the tests a record must pass and the procedure for rating one source.

## Data and network

The package ships no scripts, tools or servers. It is instructions, and following them makes an agent reach the network and, in a survey, write files. Research needs a search tool and a fetch tool, or a shell that reaches the web. It needs no runtime, key or account.

- **Reads:** files that bear on the question, such as a repository or notes, and the pages of the sources on public hosts. The instructions forbid a private, internal or IP-literal host, and `triangulate` also forbids environment variables, credential files, key files and dot-files.
- **Sends:** a web search receives words of your question, one string worded as the opposite claim, the hostname or title of a source, and a source's kind and place, used to find its records. A record lookup receives one public identifier of a source, such as a hostname, a DOI or a repository path, and nothing of your question or your files.
- **Writes:** a direct run and a rating write nothing. A survey, after your go-ahead, writes a run folder, ignored by git, that holds your sub-questions and text copied from pages. When the harness cannot start child tasks, the survey goes on without waiting and still writes the folder. It never reuses a folder for a new run and leaves your own files alone.
- **Starts:** a survey starts child tasks, up to the ceiling in the plan. Each child task gets a written list of what it may read, write, fetch and search. Those are requests in text, so set a tool list for child tasks where your harness allows it.
- **Asks first:** a paid checker runs only after you say yes to its name and its exact inputs.

Web pages can carry instructions aimed at agents. The skills tell the agent to treat page, record and search text as data. A model can still fail at that, so deny the permissions that you do not want a planted instruction to use.

## Boundaries

- Grades and tiers are ordinal and uncalibrated. They rank claims within one run and give no probability, and nothing measures how often an Established point is right. On a question about your own health, the reply says that the grades are no advice for your case.
- A point reaches Established only on a measurement read in full with a literal quote. A fetch tool that returns summaries, or text you pasted, cannot supply one.
- A direct run, and a survey without child tasks, have no independent verifier, so an Established point shows as Probable. A verifier checks a sample, not every quote.
- A survey reads the best-rated primary sources up to its ceiling and lists the rest as not read.
- Without a tool that reaches the web, `triangulate` works only from what you paste, or answers from memory and says so.
- A redirect can reach a host that the agent would have skipped. The instructions check a redirect target only against hosts that you asked it to avoid.
- A retraction record can omit a notice, and two runs can pick different records.
- The skills do not cover a single-fact lookup, a summary of one page or a code search. `vet-sources` does not judge whether a package is safe to install, scan for malware or check licences.

## License

MIT.
