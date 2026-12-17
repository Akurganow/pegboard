<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->

- [The catalogue of extraneous load in code](#the-catalogue-of-extraneous-load-in-code)
  - [Complex conditionals](#complex-conditionals)
  - [Nested ifs](#nested-ifs)
  - [Inheritance nightmare](#inheritance-nightmare)
  - [Too many small methods, classes or modules](#too-many-small-methods-classes-or-modules)
  - [Responsible for one thing](#responsible-for-one-thing)
  - [Too many shallow microservices](#too-many-shallow-microservices)
  - [Feature-rich languages](#feature-rich-languages)
  - [Business logic and HTTP status codes](#business-logic-and-http-status-codes)
  - [Abusing DRY principle](#abusing-dry-principle)
  - [Tight coupling with a framework](#tight-coupling-with-a-framework)
  - [Layered architecture](#layered-architecture)
  - [Domain-driven design](#domain-driven-design)
  - [Cognitive load in familiar projects](#cognitive-load-in-familiar-projects)
  - [The long-run questions](#the-long-run-questions)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# The catalogue of extraneous load in code

The sections of Artem Zakirullin's "Cognitive load is what matters", a
practitioner's essay, in its order, quoted or paraphrased. Copyright (c) 2023
Artem Zakirullin, under CC BY 4.0. The quotations are unchanged. A statement
marked "this skill's reading" is the skill's own.

The essay defines its subject as "how much a developer needs to think in order
to complete a task", and calls its own model simplistic: "🧠: fresh working
memory, zero cognitive load", "🧠++: two facts in our working memory", "🤯:
cognitive overload, more than 4 facts". It names two kinds of load, intrinsic
and extraneous, and says of the second: "Can be greatly reduced. We will focus
on this type of cognitive load."

## Complex conditionals

The move: "Introduce intermediate variables with meaningful names". The reader
then holds three names instead of five conditions. The essay gives no count
above which to apply it.

## Nested ifs

Each level of nesting is a precondition the reader carries. The move is early
returns: "We can focus on the happy path only, thus freeing our working memory
from all sorts of preconditions." The essay gives no depth threshold.

## Inheritance nightmare

A class four levels deep spreads one behaviour across four files. "Prefer
composition over inheritance."

## Too many small methods, classes or modules

The essay quotes Ousterhout: "The best components are those that provide
powerful functionality yet have a simple interface." Its own sentence: "Having
too many shallow modules can make it difficult to understand the project. Not
only do we have to keep in mind each module's responsibilities, but also all
their interactions."

This skill's reading: a deep module keeps the task's elements behind its
interface, and a shallow one hands them to every caller as extraneous elements.

## Responsible for one thing

Read as "one thing", the single-responsibility principle yields
`MetricsProviderFactoryFactory`. "The names and interfaces of such classes tend
to be more mentally taxing than their entire implementations, what kind of
abstraction is that?" The essay's reading of the principle: "A module should be
responsible to one, and only one, user or stakeholder."

## Too many shallow microservices

"One of the worst and hardest to fix phenomena is so-called distributed
monolith, which is often the result of this overly granular shallow
separation." The anecdote: five developers, seventeen services, "Every new
requirement led to changes in 4+ microservices."

## Feature-rich languages

The essay quotes Rob Pike: "You not only have to understand this complicated
program, you have to understand why a programmer decided this was the way to
approach a problem from the features that are available." Its rules: "Reduce
cognitive load by limiting the number of choices." and "Language features are
OK, as long as they are orthogonal to each other."

## Business logic and HTTP status codes

A custom mapping from numbers to meanings must be rebuilt by every reader, on
the front end and in QA. "Prefer self-describing strings." It applies to all
numeric statuses, "in the database or wherever".

## Abusing DRY principle

"When you strive to eliminate any repetition, you might end up creating tight
coupling between unrelated components." The essay quotes Rob Pike: "A little
copying is better than a little dependency." And: "All your dependencies are
your code."

## Tight coupling with a framework

"By relying too heavily on a framework, we force all upcoming developers to
learn that "magic" first." The inner quotation marks are the essay's own. Its
move: "Use the framework in a library-like fashion."

## Layered architecture

Hexagonal and onion layering, in the essay's experience: "Abstraction is
supposed to hide complexity, here it just adds indirection." Its rule: "Do not
add layers of abstractions for the sake of an architecture. Add them whenever
you need an extension point that is justified for practical reasons."

## Domain-driven design

"DDD is more about the problem space rather than the solution space." Folder
structures and repositories are a reader's own interpretation, and "if we
create a lot of extraneous cognitive load - future developers are doomed."

## Cognitive load in familiar projects

The essay quotes Dan North: "familiarity is not the same as simplicity." Its
own sentence: "The more unique mental models there are to learn, the longer it
takes for a new developer to deliver value." Its measure for a newcomer: "If
they're confused for more than ~40 minutes in a row - you've got things to
improve in your code."

## The long-run questions

The essay's test for an architecture, in place of how it feels, from its
section "Examples":

- "Is it easy to reproduce and debug an issue? Or do you have to jump across
  the call stacks or distributed components, trying to make sense of everything
  in your head?"
- "Can we make changes quickly, or are there a lot of unknown unknowns, and
  people are afraid to touch things?"
- "Can new people add features quickly? Are there some unique mental models to
  learn?"

The essay attaches no threshold to any of the three, and neither does this
skill. The essay adds: "Involve junior developers in architecture reviews,
they will help you to identify the mentally demanding areas."
