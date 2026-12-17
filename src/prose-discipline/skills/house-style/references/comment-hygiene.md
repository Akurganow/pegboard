# Comment hygiene: depth

Extends "Code comments" in the core rules. A comment earns its place by saying what the code cannot. That is a reason, a contract callers rely on, or an outside constraint such as a rate limit. A reason with no named source is this standard's own.

## What published guidance says

The Google C++ Style Guide says not to state the obvious and to explain why. Ousterhout and Martin both hold that some information cannot live in code. Git's CodingGuidelines say that "comments invariably tend to stale out when the code they were describing changes", so each comment must carry something the code cannot.

## What to delete

- **Narrator comments** ("This function handles", "Here we"). The name and signature already say it, and the comment rots when the code changes.
- **Step and trivial markers** (`// Step 1:`, `// Increment the counter`). Order and names speak. A numbered comment inside a non-obvious algorithm may stay when it states the purpose of the step.
- **Committed doubt** ("should work", "probably", "hopefully"). A reader cannot tell a real doubt from a forgotten one. Check the behavior, then delete the comment or pin the behavior with a test.
- **Section dividers** (`// =====`). A region that needs a banner needs its own file, class or export.

An accurate comment that states the obvious is deleted too.
