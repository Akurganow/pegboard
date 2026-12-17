# Sources of the house-style skill

The works the standard rests on, except a rule that a reference marks as this standard's own.

## The standard

- ASD-STE100, "Simplified Technical English", Issue 9, 2025. Read in full. Used: rules 1.8, 1.11, 2.1, 3.6, 4.2 to 4.5, 5.1 to 5.3, 6.3, 6.5, 6.6, 8.1, 8.6 and 8.7. Rests on it: the limits of 20 and 25 words, the paragraph limit, the noun cluster limit, whole sentences with articles and connectives, one word for one thing, the semicolon rule, the active voice and the count of quoted text as one word.

## Review comments, commits and code comments

- Paul Slaughter, "Conventional Comments", site, 2025. Used: the label and decoration syntax, the list of labels, the advice to pair `issue:` with a suggestion, `question:` for an unsure problem, and the warning about false praise. Rests on it: the review comment rule and the review comment section of `artifact-formats.md`.
- Google, "How to write code review comments", in Google's engineering practices documentation. Used: the discussion of how explicit a reviewer should be, and the labels on review comments. Rests on it: the point in `artifact-formats.md` where the standard takes a position on explicit fixes, and the nearest practice to the severity words.
- Google, "Writing good CL descriptions", in Google's engineering practices documentation. Used: the first line says what is done, and the body gives the problem, the reason for the approach and its shortcomings. Rests on it: the change description section of `artifact-formats.md`.
- Git project, "SubmittingPatches". Used: an imperative subject without a period. Rests on it: the commit subject rule.
- Tim Pope, "A Note About Git Commit Messages", tbaggery, 2008. Used: a summary of 50 characters or fewer, a body wrapped near 72 columns, and a body only for the why. Rests on it: the commit message section of `artifact-formats.md`.
- Linux kernel project, "Submitting patches: the essential guide to getting your code into the kernel". Used: the 75-column wrap of the body. Rests on it: the remark that the wrap column is a project choice.
- Git project, "CodingGuidelines". Used: the statement that comments tend to stale out when the code changes. Rests on it: the deletion of comments that repeat the code, in `comment-hygiene.md`.
- Google, "Google C++ Style Guide", chapter "Comments", section "Implementation Comments", subsection "Don'ts". Used: do not state the obvious, and explain why. Rests on it: the code comment rule.
- John Ousterhout and Robert Martin, "A Philosophy of Software Design vs Clean Code", recorded discussion, 2024 to 2025. Used: the point both hold that some information cannot live in code. Rests on it: the code comment rule that a comment says what the code cannot.

## Style guides

- Google, "Google developer documentation style guide", page "Word list". Used: the entries for "in order to", "utilize" and "leverage". Rests on it: the plain-words table in `vocabulary.md`.
- Google, "Google developer documentation style guide", page "Procedures". Used: state the action first and the justification second. Rests on it: the rule that a reason follows a step in its own sentence.
- Google, "Google developer documentation style guide", page "Avoid excessive claims". Used: the call for factual statements. Rests on it: the replacement of a claim of importance by its consequence or number, in `slop-pruning.md`.
- U.S. General Services Administration, Digital.gov, "Plain Language Guide Series", page "Style". Used: the word-choice table, which pairs "at this point in time" with "now". Rests on it: the plain-words table in `vocabulary.md`.
- U.S. General Services Administration, Digital.gov, "Plain Language Guide Series", page "Clear and short". Used: one idea in each sentence, with no word limit. Rests on it: the comparison of sentence limits in `structural-rules.md`.
- Sara Vincent, "Sentence length: why 25 words is our limit", Inside GOV.UK, 2014. Used: the limit of 25 words. Rests on it: the comparison of sentence limits in `structural-rules.md`.
- GOV.UK Design System, "Error message". Used: say what happened and how to fix it. Rests on it: the error message rule.
- Microsoft, "Error Messages in Windows 7", Windows UX guide, Win32 apps documentation. Used: problem, cause and solution, and leaving out a solution that is trivial to deduce. Rests on it: the error message rule.
- Microsoft, "Microsoft Style Guide", page "Top 10 tips for Microsoft style and voice", tip "Get to the point fast". Used: lead with what is most important. Rests on it: the entry on setups that delay the fact, in `slop-pruning.md`.

## Guides for models

- Agent Skills, "Best practices for skill creators". Used: explaining why is more effective than rigid directives. Rests on it: the rule that a brief states the goal and what it serves.
- Anthropic, "Prompting best practices". Used: a stated purpose lets an agent decide unforeseen cases. Rests on it: the agent instructions and briefs section of `artifact-formats.md`.
- Anthropic, "Prompting Claude Fable 5". Used: the final message as the reader's first look, the outcome first, the one or two things needed from the reader, each explained as if new, saying what is not verified, clear over short, and references to thinking the user never saw. Rests on it: the final report, unverified claim and choppy text rules, and the session narrative entry in `slop-pruning.md`.
- Anthropic, "Prompting Claude Fable 5.2". Used: updates that say what the model found and does next, a text-only client that can look silent, readers who have not seen the tool calls or files, no terms made up during the work, hard limits that make prose choppy, and STE without numbers. Rests on it: the progress update and final report rules, the guard against choppy text and the coined labels entry.
- Anthropic, "Prompting Claude Opus 5". Used: one update when something important turns up or the direction changes. Rests on it: the progress update rule.
- Anthropic, "Prompting Claude Sonnet 5.5". Used: name the check not run, and do not report the change as done. Rests on it: the rule on what was not verified.
- OpenAI, "Using GPT-6", section "Prompting best practices". Used: its list of slop words and phrases to avoid, which holds the shape "This isn't about X. It's about Y." Rests on it: the negative parallelism entry in `slop-pruning.md` and the last row of the signals table in `vocabulary.md`.

## Papers

- Bam Bahadur Kadayat and Evelyn Eika, "Impact of Sentence Length on the Readability of Web for Screen Reader Users", in "Universal Access in Human-Computer Interaction. Design Approaches and Supporting Technologies", Lecture Notes in Computer Science, 2020, pp. 261-271. Abstract only. Used: 21 participants, audio, best comprehension at 16 to 20 words. Rests on it: the comparison of sentence limits in `structural-rules.md`.
- Dmitry Kobak, Rita González-Márquez, Emőke-Ágnes Horvát and Jan Lause, "Delving into LLM-assisted writing in biomedical publications through excess vocabulary", Science Advances, volume 11, issue 27, 2025. Used: excess ratios of words in 15 million PubMed abstracts. Rests on it: the first row of the signals table in `vocabulary.md`.
- Tom S. Juzek and Zina B. Ward, "Why Does ChatGPT 'Delve' So Much? Exploring the Sources of Lexical Overrepresentation in Large Language Models", 31st International Conference on Computational Linguistics (COLING), 2025. Used: the rate of "delves" per million words from 2020 to 2024. Rests on it: the second row of the signals table.
- Weixin Liang, Zachary Izzo, Yaohui Zhang, Haley Lepp, Hancheng Cao, Xuandong Zhao, Lingjiao Chen, Haotian Ye, Sheng Liu, Zhi Huang, Daniel A. McFarland and James Y. Zou, "Monitoring AI-Modified Content at Scale: A Case Study on the Impact of ChatGPT on AI Conference Peer Reviews", ICML, 2024. Used: the likelihood ratios of words in ICLR 2024 reviews. Rests on it: the third row of the signals table.

## A field guide

- Wikipedia, "Wikipedia:Signs of AI writing". Used: the sections "High density of 'AI vocabulary' words", "Overuse of em dashes" and "Negative parallelisms", its notes on claims of significance, vague attribution and summary endings, and the page's statement that its list is descriptive, not prescriptive. Rests on it: the signals table and the entries in `slop-pruning.md` on negative parallelism, summary endings, significance tails and vague attribution.
