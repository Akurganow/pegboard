# Slop pruning: depth

Extends "Replies" and "Vocabulary" in the core rules. Delete a pattern and keep the fact it stood in front of. A pattern is a signal of generated text, so check that a fact is left.

- **Negative parallelism** ("This isn't just X, it's about Y"). Wikipedia's field guide names it, and OpenAI's guide "Using GPT-6" lists the shape among slop phrases to avoid.
- **Setups that delay the fact** ("The catch?", "Here's the thing"). These are this standard's own examples of the shape. The rule they break has a source: lead with what matters most (Microsoft Style Guide, top ten tips).
- **Filler openers and closers** ("It's worth noting that", "In summary", "I hope this helps", "Would you like me to..."). The sentence after an opener is the content, and a closing summary restates what the reader just read.
- **Significance tails and vague attribution** ("highlighting its role", "Experts argue"). Replace the tail with the consequence or number, and name the source or delete the claim. "A robust, comprehensive solution" cannot be checked, and "The service retries three times and then fails over" can. Google's developer documentation style guide asks for factual statements ("Avoid excessive claims").
- **Coined labels** ("the sweep", "mode B"). Anthropic's Prompting Claude Fable 5.2 says not to use a term made up during the work. Say what the thing is, because a label such as "the sweep" names nothing to a reader who was not there.
- **Session-process narrative** ("An independent agent reviewed the change and returned PASS") in text that outlives the session. Anthropic's Prompting Claude Fable 5 lists references to thinking the user never saw among the causes of hard-to-follow text. Delete the machinery and keep the result.
