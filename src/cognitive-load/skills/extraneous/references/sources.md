<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->

- [Sources](#sources)
  - [The practitioner essay](#the-practitioner-essay)
  - [The theory](#the-theory)
  - [The measures](#the-measures)
  - [The studies of programmers](#the-studies-of-programmers)
  - [Language-model agents as readers of code](#language-model-agents-as-readers-of-code)
  - [Not read](#not-read)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# Sources

The works the references rest on. Each entry names the work, says how much of
it was read, "full text" or "abstract only", and says what rests on it.
Nothing is quoted from a work that was not read.

## The practitioner essay

- Artem Zakirullin, "Cognitive load is what matters", an essay self-published
  online, 2023, revised since, under CC BY 4.0. Full text. The catalogue of
  extraneous load rests on it: its sections from "Complex conditionals" to
  "Cognitive load in familiar projects", the figure of about forty minutes of
  confusion in the last of them, the long-run questions of its section
  "Examples", and its note on the informal sense of "cognitive load" in its
  section "Cognitive load".

## The theory

- Paul Chandler and John Sweller, "Cognitive Load Theory and the Format of
  Instruction", *Cognition and Instruction* 8(4), 1991, pp. 293-332. Full
  text. Page 296 states the aim of reducing extraneous load.
- John Sweller, "Cognitive load theory, learning difficulty, and
  instructional design", *Learning and Instruction* 4(4), 1994, pp. 295-312.
  Full text. Its section "Element Interactivity and Cognitive Load" separates
  intrinsic from extraneous load.
- John Sweller, Jeroen J. G. van Merriënboer and Fred G. W. C. Paas,
  "Cognitive Architecture and Instructional Design", *Educational Psychology
  Review* 10(3), 1998, pp. 251-296. Full text. Pages 259 and 261 define
  element interactivity and its count by expertise, p. 259 germane load,
  p. 264 the additive model, and p. 278 split attention as extraneous load.
- Fred Paas, Alexander Renkl and John Sweller, "Cognitive Load Theory and
  Instructional Design: Recent Developments", *Educational Psychologist*
  38(1), 2003, pp. 1-4. Full text. The additive model of the three loads.
- Slava Kalyuga, Paul Ayres, Paul Chandler and John Sweller, "The Expertise
  Reversal Effect", *Educational Psychologist* 38(1), 2003, pp. 23-31. Full
  text. Its abstract names the expertise reversal effect.
- John Sweller, "Element Interactivity and Intrinsic, Extraneous, and Germane
  Cognitive Load", *Educational Psychology Review* 22(2), 2010, pp. 123-138.
  Abstract only. Element interactivity as the mechanism of both loads, the
  line between interactivity the task needs and interactivity the procedure
  adds, and germane load defined through intrinsic load.
- Ton de Jong, "Cognitive load theory, educational research, and
  instructional design: some food for thought", *Instructional Science*
  38(2), 2010, pp. 105-134. Full text. The doubt that the three loads can be
  told apart.
- Slava Kalyuga, "Cognitive Load Theory: How Many Types of Load Does It Really
  Need?", *Educational Psychology Review* 23(1), 2011, pp. 1-19. Abstract
  only. Germane load as indistinguishable from intrinsic load.
- John Sweller, Jeroen J. G. van Merriënboer and Fred Paas, "Cognitive
  Architecture and Instructional Design: 20 Years Later", *Educational
  Psychology Review* 31(2), 2019, pp. 261-292. Full text. Page 264 gives the
  definitions the skill sorts by and germane load as a redistribution, p. 261
  the limits of working memory, pp. 265, 268 and 277 the three effects, p. 281
  the two basic categories, and Table 1 the dates of the first reports.
- Nelson Cowan, "The magical number 4 in short-term memory: A reconsideration
  of mental storage capacity", *Behavioral and Brain Sciences* 24(1), 2001,
  pp. 87-114. Full text. Section 1.3, p. 89, defines a chunk; the abstract
  gives the limit of about four chunks and its condition.
- George A. Miller, "The Magical Number Seven, Plus or Minus Two: Some Limits
  on our Capacity for Processing Information", *Psychological Review* 63,
  1956, pp. 81-97. Full text. The sections "Recoding" and "Summary": chunking,
  and his doubt about the number seven.
- Rodrigo Duran, Albina Zavgorodniaia and Juha Sorva, "Cognitive Load Theory
  in Computing Education Research: A Review", *ACM Transactions on Computing
  Education* 22(4), 2022, pp. 1-27. Abstract only. How computing papers use
  the theory.

## The measures

- G. Ann Campbell, "Cognitive Complexity: A new way of measuring
  understandability", SonarSource, version 1.7, 2023. Full text. The counting
  rules, Appendix B3, and the section "Ignore shorthand".
- PMD, Java rule "CognitiveComplexity" in the category "Design". The rule's
  description: the default of 15.
- SonarSource, Java rule S3776, "Cognitive Complexity of methods should not be
  too high". The rule's description: its definition of the measure, with no
  claim of validation.
- SonarSource, SonarJS, rule S3776. The rule's source: the default threshold
  of 15.
- Marvin Muñoz Barón, Marvin Wyrich and Stefan Wagner, "An Empirical
  Validation of Cognitive Complexity as a Measure of Source Code
  Understandability", Proceedings of the 14th ACM/IEEE International
  Symposium on Empirical Software Engineering and Measurement (ESEM), 2020,
  pp. 1-12. Full text. The abstract's findings and the table of section 4.
- Alberto Luiz Oliveira Tavares de Souza and Victor Hugo Santiago Costa Pinto,
  "Toward a Definition of Cognitive-Driven Development", IEEE International
  Conference on Software Maintenance and Evolution (ICSME), 2020,
  pp. 776-778. Full text. Section III gives the points per element and the
  limits per unit; the abstract claims lower maintenance effort.
- Google, "Small CLs", Google Engineering Practices Documentation. Full text.
  The sections "Why Write Small CLs?" and "What is Small?".

## The studies of programmers

- Norman Peitek, Sven Apel, Chris Parnin, André Brechmann and Janet Siegmund,
  "Program Comprehension and Code Complexity Metrics: An fMRI Study", ICSE
  2021, pp. 524-536. Abstract only. Textual size and vocabulary size against
  attention and working memory.
- Michael Hansen, Robert L. Goldstone and Andrew Lumsdaine, "What Makes Code
  Hard to Understand?", preprint, 2013. Full text. The counts are from its
  participants section, the finding on experience from its abstract.
- Sarah Fakhoury, Yuzhan Ma, Venera Arnaoudova and Olusola Adesope, "The
  Effect of Poor Source Code Lexicon and Readability on Developers' Cognitive
  Load", Proceedings of the 26th Conference on Program Comprehension (ICPC),
  2018, pp. 286-296. Abstract only. Linguistic antipatterns and load.
- Sarah Fakhoury, Devjeet Roy, Yuzhan Ma, Venera Arnaoudova and Olusola
  Adesope, "Measuring the Impact of Lexical and Structural Inconsistencies on
  Developers' Cognitive Load during Bug Localization", *Empirical Software
  Engineering* 25(3), 2020, pp. 2140-2178. Full text of the submitted
  manuscript, not the journal version. Lexical against structural
  inconsistencies. Its first 15 participants come from the 2018 paper.
- Tobias Baum, Kurt Schneider and Alberto Bacchelli, "Associating Working
  Memory Capacity and Code Change Ordering with Code Review Performance",
  *Empirical Software Engineering* 24(4), 2019, pp. 1762-1798. Full text of
  the authors' manuscript. Working memory span against defects found in review.
- Will Crichton, Maneesh Agrawala and Pat Hanrahan, "The Role of Working
  Memory in Program Tracing", Proceedings of the CHI Conference on Human
  Factors in Computing Systems, 2021, pp. 1-13. Abstract only. The variable
  and value pairs held while tracing.
- José Aldo Silva da Costa, Rohit Gheyi, José Júnior Silva da Costa, Márcio
  Ribeiro, Rodrigo Bonifácio, Hyggo Almeida, Ana Carla Bibiano and Alessandro
  Garcia, "Refactoring for Novices in Java: An Eye Tracking Study on the
  Extract vs. Inline Methods", *Journal of Systems
  and Software* 237, 2026, article 112825. Abstract only, of the preprint.
  Extract against inline method for novices.
- Rina Miyata Harsch, Jeffrey K. Bye, Vasile Rus and Panayiota Kendeou, "Can
  We Extend the Reverse Cohesion Effect to Programming Contexts?",
  Proceedings of the 47th Annual Conference of the Cognitive Science Society,
  2025. Full text. The finding on reverse cohesion is from its abstract.
- Lucian Gonçales, Kleinner Farias, Bruno da Silva and Jonathan Fessler,
  "Measuring the Cognitive Load of Software Developers: A Systematic Mapping
  Study", ICPC 2019, pp. 42-52. Abstract only. A map of how developers' load
  is measured.
- Marvin Wyrich, Justus Bogner and Stefan Wagner, "40 Years of Designing Code
  Comprehension Experiments: A Systematic Mapping Study", *ACM Computing
  Surveys* 56(4), 2023, pp. 1-42. Full text of the preprint, not the journal
  version. A map of code comprehension experiments. A corrigendum to the
  journal version was not read, so the count of 95 experiments is the
  preprint's.

## Language-model agents as readers of code

All four are preprints, read in the abstract only.

- Cuong Chi Le, Minh V. T. Pham, Cuong Duc Van, Hoang N. Phan, Huy N. Phan
  and Tien N. Nguyen, "When Names Disappear: Revealing What LLMs Actually
  Understand About Code", 2025. Removing identifier names degrades the tasks.
- Felix Mächtle, Jan-Niclas Serr, Nils Loose and Thomas Eisenbarth, "Beyond
  Accuracy: Characterizing Code Comprehension Capabilities in (Large)
  Language Models", 2026. The AUROC figures.
- Chen Xie, Xiaodong Gu, Yuling Shi and Beijun Shen, "Rethinking Code
  Complexity Through the Lens of Large Language Models", 2026. No consistent
  correlation of classical metrics with model success.
- Shaswat Patel, Betty Li Hou, Arun Purohit, Kai Xu, Jane Pan, He He and
  Valerie Chen, "Is Agent Code Less Maintainable Than Human Code?", 2026. The
  drop in resolved tasks on agent code.

## Not read

The 2019 paper cites both as the first reports of their effects. Their titles,
dates and pages are from its Table 1 and reference list.

- John Sweller and G. A. Cooper, "The use of worked examples as a substitute
  for problem solving in learning algebra", *Cognition and Instruction* 2,
  1985, pp. 59-89. The worked-example effect.
- R. Tarmizi and John Sweller, "Guidance during mathematical problem solving",
  *Journal of Educational Psychology* 80, 1988, pp. 424-436. The
  split-attention effect.
