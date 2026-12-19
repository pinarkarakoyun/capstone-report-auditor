# Academic Writing and Research Quality

Use in Stage 3. Severities are starting points; the definitions in SKILL.md govern. University guidelines override everything here.

## Contents
1. Section-by-section review
2. Argument and coherence
3. Language
4. Figures, tables and equations
5. Terminology
6. Worked corrections

## 1. Section-by-section review

### Abstract
- States problem, approach, main result and conclusion, in that order of importance. An abstract that only announces topics ("testing is discussed") is MINOR.
- Every number and claim also appears in the body with the same value. A result found only in the abstract is MAJOR.
- If the report has abstracts in two languages, compare them sentence by sentence for meaning, numbers and scope.

### Introduction, problem statement and objectives
- **Problem:** who has it, in what setting, and what evidence shows it exists? A problem supported only by "nowadays technology is developing rapidly" is MAJOR.
- **Gap:** what do existing solutions not do? This must agree with the related work section.
- **Objectives:** each one can be judged as met or not. "Make a user-friendly system" cannot; "reach a mean SUS score of at least 70 with 20 students" can. Do not supply the target value yourself.
- **Scope:** inclusions and exclusions are explicit. Keep the list for check C11.
- List every objective. Each must reappear in the results or conclusion (check C10).

### Literature review and related work
- Organised by theme or approach, not as one paragraph per source.
- Compares sources and states what each lacks relative to this project. A list of summaries without comparison is MAJOR.
- Comparison tables: criteria are defined, applied to every system, and not chosen so that only this project scores "yes".
- Claims such as "no existing system does X" need a described search. Otherwise UNSUPPORTED, usually MAJOR.
- Product websites are acceptable evidence for product features, not for scientific claims.

### Methodology
- A reader could repeat the process: development model, tools with versions, data sources, participants, evaluation procedure.
- The named process matches the described one. "We used Scrum" with no sprints, backlog or reviews is UNSUPPORTED.
- Technology choices are justified by project needs and compared with at least one alternative.
- Studies with people report number, recruitment, tasks, instruments, consent and, where the institution requires it, ethics approval.
- Machine learning projects report dataset source, size and licence, split, baseline, metrics, and how leakage between training and test data was avoided.

### Results and discussion
- Results present what was observed; discussion explains it. Check that interpretation is not presented as observation.
- Every result traces to a described method. A result without a method is CRITICAL if a central claim depends on it.
- Percentages give the base: "80%" of 5 users is 4 people. Recalculate totals, averages and percentages from the tables.
- "Significant" is used statistically only when a test, its assumptions and a p-value or interval are reported.
- A SUS score is a 0–100 score, not a percentage.
- Negative or unexpected results are reported. Their absence is not proof of concealment; recommend a limitations paragraph.

### Conclusion and future work
- Answers each objective in turn with the evidence, and introduces no new result.
- Claims do not exceed the results: a prototype tested by 10 classmates does not "solve" a national problem.
- Limitations are specific. Future work follows from them and does not quietly list features described as complete elsewhere (check C11).

## 2. Argument and coherence

- **Reverse outline:** write one sentence per section stating its point. Sections with no point, or the same point twice, are findings.
- **Chain test:** problem → gap → objectives → requirements → design → implementation → tests → results → conclusion. Name the first broken link.
- **Promise test:** check every "as explained in", "will be discussed" and "see Section X" against its target.
- **Claim test:** for each strong claim (first, best, secure, scalable, efficient, real-time), find its evidence. Without it, mark UNSUPPORTED and suggest bounded wording.

## 3. Language

| Check | Detect | Starting severity |
|---|---|---|
| Tense | Completed work in future tense ("the system will be developed"), often left over from the proposal | MINOR; MAJOR if it is unclear what was built |
| Informality | Contractions, slang, exclamation marks, marketing words ("amazing", "revolutionary") | MINOR |
| Person and voice | Follow the guideline; otherwise accept "we" or passive, used consistently | MINOR |
| Vague quantity | "many", "fast", "various", "etc." where a value or full list is expected | MINOR; MAJOR in requirements or results |
| Ambiguous reference | "this", "it", "the system" with more than one possible referent | MINOR |
| Long sentences | Several ideas joined by commas; propose a split | MINOR |
| Translation artefacts | Word order or false equivalents from another language | MINOR |
| Mixed language | Labels or screenshots in a different language from the text, without explanation | MINOR |
| Abrupt change of style | Describe the change; do not infer its cause | SUGGESTION |

For repeated language errors, report the pattern once, with up to five located examples and the number found. Do not write one finding per typo.

## 4. Figures, tables and equations

- Numbering has no gaps or duplicates and follows one scheme (Figure 3.2 or Figure 14, not both).
- Each item is cited in the text before or near where it appears, and the citation points to the right item.
- Captions describe the content: "Login sequence for a registered student", not "Diagram 1".
- Caption position follows the guideline. Without one, table captions above and figure captions below is the common convention.
- Text is legible at 100% zoom or in print. An unreadable core diagram is MAJOR because it cannot be reviewed.
- Adapted images and tables cite the source and, where needed, permission.
- Charts have labelled axes, units and an honest baseline; chart values match the table.
- Equations are numbered if referenced, and every symbol is defined.
- Screenshots contain no real personal data, keys or tokens. A visible live credential is CRITICAL. Tell the user without repeating the value.

## 5. Terminology

1. List the key nouns: roles, modules, entities, technologies, the project name.
2. Group variants: user, member and customer; admin and administrator; Node, NodeJS and Node.js.
3. Decide whether each group is one concept (choose one term) or several (define each). If unclear, AUTHOR DECISION.
4. Expand abbreviations at first use in the body, use them consistently after that, and match the abbreviation list.
5. Use official product spelling: PostgreSQL, JavaScript, GitHub, MySQL.

## 6. Worked corrections

| Original | Problem | Correction |
|---|---|---|
| "The system is very fast and secure." | Two unmeasured claims | "The system responded in `[AUTHOR: measured value and conditions]`. Passwords are hashed with `[AUTHOR: algorithm]`." |
| "Users loved the application." | Unsupported, informal | "`[AUTHOR: n]` of `[AUTHOR: N]` participants rated the application `[AUTHOR: scale and result]`." If no study took place, delete the sentence. |
| "The application will use a REST API." (implementation chapter) | Proposal tense | "The application uses a REST API.", after the author confirms it was built |
