<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->

- [What can be counted, and what the studies on code found](#what-can-be-counted-and-what-the-studies-on-code-found)
  - [Cognitive Complexity](#cognitive-complexity)
  - [Intrinsic Complexity Points](#intrinsic-complexity-points)
  - [Studies of programmers](#studies-of-programmers)
  - [A size that reviewers use](#a-size-that-reviewers-use)
  - [Language-model agents as readers of code](#language-model-agents-as-readers-of-code)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# What can be counted, and what the studies on code found

Two published counts of a unit of code, the studies of programmers, and the
studies of language-model agents. This skill measured nothing. Every default
or threshold below is the choice of the tool or authors named.

## Cognitive Complexity

G. Ann Campbell, SonarSource, "Cognitive Complexity: A new way of measuring
understandability", version 1.7, 2023. It counts per function: one for each
break in linear flow (`if`, `else if`, `else`, ternary, `switch`, loops,
`catch`, labelled jumps, runs of binary logical operators, each method in a
recursion cycle), plus one per nesting level of an `if`, ternary, `switch`,
loop or `catch`. `else if` and `else` get no nesting increment (Appendix B3).
Shorthand adds nothing (section "Ignore shorthand"): "Cognitive Complexity
does not increment for methods", so extracting a method lowers the count.

PMD's rule description: it "reports methods with a complexity of 15 or more".
SonarJS's ESLint rule defaults to 15. SonarSource's Java rule S3776 calls it
"a measure of how hard it is to understand the control flow of a unit of code"
and claims no validation.

Validation: Muñoz Barón, Wyrich and Wagner, ESEM 2020, a random-effects
meta-analysis of 10 earlier studies, 427 snippets, about 24,000 human
evaluations. The abstract reports a positive correlation with comprehension
time and subjective ratings, and "mixed results" for correctness. Weighted mean
correlations:

| Variable | Studies | Snippets | Range | Weighted mean |
| :-- | --: | --: | :-- | --: |
| Time | 9 | 327 | -0.03 to 0.94 | 0.54 |
| Subjective rating (higher means easier) | 4 | 203 | -0.57 to -0.04 | -0.29 |
| Correctness | 6 | 269 | -0.52 to 0.57 | -0.13 |
| Time and correctness combined | 6 | 269 | -0.10 to 0.68 | 0.40 |

This skill's reading: it counts control flow only, and does not see names,
vocabulary or the distance between a fact and its use. It bears on the
catalogue sections "Complex conditionals" and "Nested ifs".

## Intrinsic Complexity Points

Tavares de Souza and Costa Pinto, "Toward a Definition of Cognitive-Driven
Development", ICSME 2020, three pages. Section III gives the points per
element: `if`-`else` 2, `case` 1, `try`-`catch`-`finally` 3, contextual
coupling 1, a function passed as an argument 1, crosscutting infrastructure 0.
The limit per implementation unit is "five plus or minus two points, where
seven would be the limit" for web applications and mixed teams, and "ten and
twelve points" for frameworks and libraries, offered as "recommendations based
on the experiences aforementioned". The abstract says preliminary results
indicate lower maintenance effort. The paper reports no data for that claim.

This skill's reading: the paper's "intrinsic" is not the theory's. It counts
branches and coupling, which this skill's sort would often call extraneous.
Its grounding treats Miller's span as a budget of weighted syntax points,
which neither Miller nor Cowan measured. It is a hand count per unit.

## Studies of programmers

| Study | What was measured | Finding |
| :-- | :-- | :-- |
| Peitek, Apel, Parnin, Brechmann, Siegmund, ICSE 2021 | fMRI, 19 participants, short snippets | abstract: "a code's textual size drives programmers' attention, and vocabulary size burdens programmers' working memory"; supports doubts about metric validity |
| Hansen, Goldstone, Lumsdaine, 2013 | 162 participants (94 with a year or less of Python) predict the output of ten Python programs | small notational changes changed correctness and response times; experience helped in most cases and hurt where assumptions about related statements were violated |
| Fakhoury, Ma, Arnaoudova, Adesope, ICPC 2018 | fNIRS and eye tracking, 15 participants | abstract: linguistic antipatterns "significantly" raise cognitive load |
| Fakhoury, Roy, Ma, Arnaoudova, Adesope, *Empirical Software Engineering*, 2020 | 25 participants, bug localization | lexical inconsistencies raise load across the snippet; both kinds lower time and success rate; "We did not find statistical evidence that structural inconsistencies increase the average cognitive load"; self-reported difficulty, load and fixation duration "do not correlate" |
| Baum, Schneider, Bacchelli, *Empirical Software Engineering*, 2019 | 50 participants, review of code with seeded defects | working memory span correlated with delocalized defects found, defects only findable by combining several parts of the code (tau-b 0.24, p=0.0186); with all defects 0.05 (n=45), with localized defects -0.01; small changes were reviewed more effectively; one experiment |
| Crichton, Agrawala, Hanrahan, CHI 2021 | tracing programs | abstract: "about 7 variable/value pairs" held in working memory; associations get swapped under load |
| da Costa and others, 2026 | eye tracking, 32 Java novices, extract vs inline method | abstract: extraction cut time by up to 78.8% in two tasks and raised it by up to 166.9% in simpler ones; novices switched between call sites and extracted methods even with meaningful names. Bears on "Too many small methods" |
| Harsch, Bye, Rus, Kendeou, Cognitive Science Society 2025 | novices and experts; a text-comprehension effect in which cohesion helps novices and not experts | abstract: "fail to find robust evidence for a reverse cohesion effect" in code |

Three more are maps and give no finding about code. Gonçales and others, ICPC
2019: 33 of 2,612 articles on measuring developers' load, 55% using EEG.
Wyrich, Bogner and Wagner, *ACM Computing Surveys*, 2023: 95 code
comprehension experiments from 1979 to 2019. Duran, Zavgorodniaia and Sorva,
2022: how computing-education papers use the theory.

None of these studies tests a named cognitive load effect (split attention, worked
example, expertise reversal) on code reading, and none measures intrinsic,
extraneous or germane load as such. They measure time, correctness, ratings
and physiological signals.

## A size that reviewers use

Google's "Small CLs", section "What is Small?": "100 lines is usually a
reasonable size for a CL, and 1000 lines is usually too large, but it's up to
the judgment of your reviewer", and a change spread across many files counts
as larger. The reason given is reading, not load. Its section "Why Write Small
CLs?" says a small change is "Reviewed more thoroughly" and "Less likely to
introduce bugs".

## Language-model agents as readers of code

Abstracts of preprints. Removing identifier names degrades summarization and
execution tasks (Le and others 2025). Classical complexity metrics correlate
minimally or not at all with model success on code benchmarks: AUROC 0.63,
against 0.86 for trained shadow models (Mächtle and others 2026), and no
consistent correlation (Xie and others 2026). Agents building on agent code
resolve fewer tasks than on human code: "task resolve rate drops of up to
13.1%" (Patel and others 2026, abstract). None of them is a controlled study that varies
one code structure (nesting, indirection, file layout) and measures agent
success. This skill's reading: it cannot say that the structures of the
catalogue cost an agent what they cost a newcomer.
