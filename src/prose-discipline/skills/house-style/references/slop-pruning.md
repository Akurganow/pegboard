# Slop pruning: depth

Extends "Replies" and "Vocabulary" in the core rules. Each pattern stands in front of a fact: pruning removes the pattern and keeps the fact.

- **Negative parallelism** ("This isn't just X, it's about Y"). Wikipedia's field guide names it, and OpenAI's guide "Using GPT-6" lists the shape among slop phrases to avoid.
- **Setups that delay the fact** ("The catch?", "Here's the thing"). These are this standard's own examples of the shape. The rule they break has a source: lead with what matters most (Microsoft Style Guide, top ten tips).
- **Filler openers and closers** ("It's worth noting that", "In summary", "I hope this helps", "Would you like me to..."). The sentence after an opener is the content, and a closing summary restates what the reader just read. Wikipedia's field guide names the summary ending.
- **Significance tails and vague attribution** ("highlighting its role", "Experts argue"), which Wikipedia's field guide names. The consequence or number replaces the tail, and a named source replaces the vague one, or the claim goes. Google's developer documentation style guide asks for factual statements ("Avoid excessive claims").
- **Coined labels** ("the sweep", "mode B"). Anthropic's Prompting Claude Fable 5.2 says not to use a term made up during the work. What the thing is replaces the label.
- **Session-process narrative** ("An independent agent reviewed the change and returned PASS") in text that outlives the session. Anthropic's Prompting Claude Fable 5 lists references to thinking the user never saw among the causes of hard-to-follow text. The result stays and the machinery goes.
