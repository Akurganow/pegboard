<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->

- [Sources](#sources)
  - [The book](#the-book)
  - [Ousterhout and Martin](#ousterhout-and-martin)
  - [Parnas](#parnas)
  - [Brooks](#brooks)
  - [Google's reviewer guide](#googles-reviewer-guide)
  - [Go names](#go-names)
  - [Nygard's decision record](#nygards-decision-record)
  - [Studies on change history](#studies-on-change-history)
  - [Studies on test-driven development and method length](#studies-on-test-driven-development-and-method-length)
  - [Not read](#not-read)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# Sources

The works the skill rests on, the part of each it uses, and how much of each
was read. A quotation in a reference names the book's section or the study.

## The book

John Ousterhout, *A Philosophy of Software Design*. First edition, Yaknyam
Press, April 2018, ISBN 978-1732102200. Second edition, Yaknyam Press, July
2021, ISBN 978-1-7321022-2-4 as the author's extract prints it, also catalogued
as 978-1732102217.

- **Used:** the fourteen red flags and their definitions, the sixteen
  principles, and the quoted passages on the definition of complexity (§2.1 to
  §2.3), depth (§4.4 to §4.6), general purpose (ch. 6), pulling complexity down
  (ch. 8), together or apart (ch. 9), errors (ch. 10), design it twice (ch. 11),
  comments (ch. 12, 13, 15), names (ch. 14), nonobvious code (ch. 18), the
  contested positions (ch. 19) and what matters (ch. 21).
- **Read:** the English text of both editions, and the author's extract of
  the second edition, which holds chapter 6, §9.8, §9.9, §12.6 and chapter 21.
  The author's page for the book says what the second edition changed. The
  preface calls the book "an opinion piece".
- **Citation:** section numbers are the second edition's. "1e" or "2e" after a
  quotation names the edition whose wording is quoted. The first edition
  numbers Conjoined Methods §9.8, not §9.7. It prints the flag boxes of
  Repetition and Special-General Mixture one section after the section that
  argues them, so the skill cites §9.3 and §9.4. Principle 6 lists pp. 61 and
  74. Page numbers are not tied to second-edition sections, so the skill cites
  chapter 8 and says p. 74 is in chapter 9. The list of flags reads "its hard"
  in the Conjoined Methods definition, and the skill quotes it as printed.

## Ousterhout and Martin

John Ousterhout and Robert Martin, "A Philosophy of Software Design vs Clean
Code", a written discussion held from September 2024 to February 2025. Full
text read. The skill quotes its sections Introductions, Method Length, Method
Length Summary, Comments, Comments Summary, Test-Driven Development and TDD
Summary. The positions on method length, comments and test-driven development
rest on it, and so do the quotations on what complexity is, on why depth is the
measure and on conjoined methods. The one *Clean Code* sentence quoted is the
one Ousterhout quotes there.

## Parnas

D. L. Parnas, "On the Criteria To Be Used in Decomposing Systems into Modules",
*Communications of the ACM* 15(12), 1972, pp. 1053-1058. Full text read. Both
quotations are from its "Conclusion". The criterion of hiding a design decision
rests on it, and so does the Temporal Decomposition flag.

## Brooks

Frederick P. Brooks, Jr., "No Silver Bullet", 1986. Read in the 1995
anniversary-edition reprint in *The Mythical Man-Month*, whose wording the
skill uses, and in the technical report TR86-020 of the University of North
Carolina, which words the accident definition "those difficulties which today
attend its production but which are not inherent". The distinction of essence
and accident rests on it.

## Google's reviewer guide

Google, "What to look for in a code review", from Google's engineering
practices documentation for reviewers. The quotations on over-engineering and
on the purpose of a comment rest on it, and so does the rule that a reason
about future need does not drop a finding.

## Go names

Andrew Gerrand, "What's in a name?", slides, Google, October 2014. Slides read.
The claim that long names obscure what the code does rests on it. Ousterhout's
reply is in the first edition's §14.5.

## Nygard's decision record

Michael Nygard, "Documenting Architecture Decisions", Cognitect blog, 15
November 2011. Full text read. Its parts are Title, Context, Decision, Status
and Consequences, in that order. The format of a recorded second design rests
on it.

## Studies on change history

These support the ingredients of the ranking by change history.

- Nachiappan Nagappan and Thomas Ball, "Use of Relative Code Churn Measures to
  Predict System Defect Density", ICSE 2005, pp. 284-292. Full text read.
- T. L. Graves, A. F. Karr, J. S. Marron and H. Siy, "Predicting Fault
  Incidence Using Software Change History", *IEEE Transactions on Software
  Engineering* 26(7), 2000, pp. 653-661. Abstract read.
- T. J. Ostrand, E. J. Weyuker and R. M. Bell, "Predicting the Location and
  Number of Faults in Large Software Systems", *IEEE Transactions on Software
  Engineering* 31(4), 2005, pp. 340-355. Abstract read.
- Raimund Moser, Witold Pedrycz and Giancarlo Succi, "A Comparative Analysis
  of the Efficiency of Change Metrics and Static Code Attributes for Defect
  Prediction", ICSE 2008, pp. 181-190. Abstract read.
- Foyzur Rahman and Premkumar Devanbu, "How, and Why, Process Metrics Are
  Better", ICSE 2013, pp. 432-441. Abstract read.
- Dag I. K. Sjøberg, Aiko Yamashita, Bente C. D. Anda, Audris Mockus and Tore
  Dybå, "Quantifying the Effect of Code Smells on Maintenance Effort", *IEEE
  Transactions on Software Engineering* 39(8), 2013, pp. 1144-1156. Abstract
  read.
- Adam Tornhill and Markus Borg, "Code Red: The Business Impact of Code
  Quality: A Quantitative Study of 39 Proprietary Production Codebases",
  International Conference on Technical Debt (TechDebt) 2022, pp. 11-20. Most
  of the full text read. The paper prints Tornhill at CodeScene, whose tool
  produces the score, and Borg at RISE and Lund University.

## Studies on test-driven development and method length

These support the evidence on test-driven development and method length.

- Yahya Rafique and Vojislav B. Mišić, "The Effects of Test-Driven Development
  on External Quality and Productivity: A Meta-Analysis", *IEEE Transactions
  on Software Engineering* 39(6), 2013, pp. 835-856. Full text read.
- Davide Fucci, Hakan Erdogmus, Burak Turhan, Markku Oivo and Natalia Juristo,
  "A Dissection of the Test-Driven Development Process: Does It Really Matter
  to Test-First or to Test-Last?", *IEEE Transactions on Software Engineering*
  43(7), 2017, pp. 597-614. Full text read.
- Davy Landman, Alexander Serebrenik and Jurgen Vinju, "Empirical Analysis of
  the Relationship between CC and SLOC in a Large Corpus of Java Methods",
  ICSME 2014, pp. 221-230. Abstract read.
- N. E. Fenton and N. Ohlsson, "Quantitative Analysis of Faults and Failures
  in a Complex Software System", *IEEE Transactions on Software Engineering*
  26(8), 2000, pp. 797-814. Abstract read.
- N. E. Fenton and M. Neil, "A Critique of Software Defect Prediction Models",
  *IEEE Transactions on Software Engineering* 25(5), 1999, pp. 675-689.
  Abstract read.
- Luca Pascarella, Fabio Palomba and Alberto Bacchelli, "Re-evaluating
  Method-Level Bug Prediction", SANER 2018, pp. 592-601. Abstract read.

## Not read

Nothing in this skill is quoted from these.

- Robert C. Martin, *Clean Code*, Prentice Hall, 2008, beyond the sentence
  Ousterhout quotes.
- The printed pages of either edition of the book. The skill cites no page
  except the two that principle 6 gives.
- The second edition's §14.6 and §19.4 bodies.
