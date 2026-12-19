# References and Citations

Use in Stage 3. Severities are starting points; the definitions in SKILL.md govern.

**Choose the style first.** Use the style the guideline requires. If it names APA, Harvard or a university variant, apply sections 1, 2 and 5 here with that style's format instead of section 3. If no style is specified, identify the one the report mostly follows and check for consistency. Recommend IEEE only when the report has no clear style.

## 1. Matching citations to references

1. List every in-text citation with its location, expanding ranges: [3]–[5] means 3, 4 and 5.
2. List every reference entry.
3. Compare both ways:

| Problem | Type | Starting severity |
|---|---|---|
| Citation with no entry | MISSING | MAJOR |
| Entry never cited | INCONSISTENT | MINOR |
| Duplicate entry | INCORRECT | MINOR |
| Numbers not in order of first appearance (IEEE) | INCORRECT | MINOR |
| Entry does not concern the statement it supports | UNSUPPORTED | MAJOR |
| Quotation without quotation marks or source | MISSING | MAJOR |

Appearances in captions and tables count when checking the order.

## 2. Verifying that sources exist

Formatting and existence are separate checks. A perfectly formatted entry may describe nothing.

1. Use the DOI at `https://doi.org/` or search the exact title in a scholarly index or publisher site, if web access is available.
2. Compare title, authors, year and venue with the entry. A DOI that opens a different paper is INCORRECT.
3. Record one status per reference:

| Status | Meaning |
|---|---|
| VERIFIED | Found, and the details match. If only secondary sources such as library or publisher records were available, say so in the detail column |
| MISMATCH | Found, but a detail differs; state which |
| NOT FOUND | Searched for and not located; say where you searched |
| NOT CHECKED | No lookup performed, for example no web access |

Search with the bibliographic details only. Do not send the report's text, or the author's name or project, to external services.

Rules:
- Never write a DOI, page range, volume or author from memory. Copy it from a source you opened, or leave `[AUTHOR: add DOI]`.
- Never replace a NOT FOUND reference with a similar real one. The author must say which source was used.
- NOT FOUND is not proof of fabrication. Ask the author for the source. Starting severity is MAJOR, or CRITICAL if several central claims rely on such sources.
- Without web access, every entry is NOT CHECKED. Say so in the report instead of judging by appearance.
- When you suggest additional literature, give only works you located during this review, with the link.

## 3. IEEE format

In the text: numbers in square brackets before the punctuation, such as "as shown in [4]." Multiple sources are [1], [3] or [1]–[3]. Specific places: [4, p. 12], [4, Fig. 2].

Patterns (angle brackets mark fields, not text to copy):

```text
Journal:     <A. B. Author> and <C. Author>, "<Article title>," <Abbrev. Journal Title>, vol. <x>, no. <x>, pp. <xxx–xxx>, <Mon.> <year>, doi: <doi>.
Conference:  <A. Author>, "<Paper title>," in <Proc. Abbrev. Conf. Name>, <City, Country>, <year>, pp. <xxx–xxx>, doi: <doi>.
Book:        <A. Author>, <Book Title>, <x>th ed. <City, Country>: <Publisher>, <year>.
Thesis:      <A. Author>, "<Title>," <M.S. thesis or Ph.D. dissertation>, <Dept.>, <Univ.>, <City, Country>, <year>.
Standard:    <Title of Standard>, <Standard number>, <year>.
Website:     <Author or Organization>. "<Page title>." <Site name>. Accessed: <Mon. day, year>. [Online]. Available: <URL>
```

- Article, paper and thesis titles are in quotation marks; journal, proceedings, book and standard titles are in italics.
- Initials come before the surname.
- List all authors up to six; for more, give the first followed by "et al."
- Article titles use sentence case: capitalise the first word and proper nouns.
- Online sources have an access date, and the link opens the cited page rather than a homepage.
- Datasets, software and AI tools are cited as the guideline requires.

Details vary between editions of the IEEE Reference Guide. Where a fine point matters, consult the current guide rather than insisting from memory.

## 4. Reporting format errors

Report recurring format errors as one MINOR finding with a table: reference number, problem, corrected entry. Corrected entries contain only details that are present in the report or verified by lookup; mark the rest `[AUTHOR: …]`.

## 5. Source quality

- Central claims rest on peer-reviewed work, standards, official documentation or official statistics. Blogs, Wikipedia, ChatGPT and similar output are not evidence for them.
- Official documentation is the right source for the behaviour of a technology.
- Sources are recent enough for the topic. Old foundational works are fine. Do not apply a fixed age limit unless the guideline has one.
- Statistics cite the original publisher, with the year of the data, not a page repeating them.
- Paragraphs containing specific facts and no citation are UNSUPPORTED. The author's own work and common knowledge need none.
- Adapted figures, code and text are cited where they are used.
- Citing a paper for something it only mentions from another source: recommend finding the original.
