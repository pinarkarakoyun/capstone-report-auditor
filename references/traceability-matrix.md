# Traceability and Cross-Section Consistency

Use in Stage 5 for every check C1–C13, and in Stage 4 when reviewing an RTM. Severities are starting points; the definitions in SKILL.md govern.

## Contents
1. Comparison procedure
2. Reviewing the author's RTM
3. Reconstructing traceability
4. What to compare in each check
5. Legitimate differences
6. Worked example

## 1. Comparison procedure

Apply to every pair:

1. **Extract** both lists from the Stage 2 inventories, with IDs and locations. Extract each side separately, so that one does not shape your reading of the other.
2. **Match by meaning, then by ID.** A matching ID with different content is a finding; matching content with a different ID is a different finding.
3. **Compare forward** (each item on side A has a partner on B) and **backward** (each item on B has a partner on A).
4. **Compare attributes** of matched items: actor, order, condition, type, value, status, name.
5. **Search before declaring a gap.** Look for synonyms, other chapters and appendices.
6. **Check legitimate differences** (section 5).
7. **Record** status, number of items compared, and finding IDs.

Report counts: "18 FRs compared with 24 test cases: 15 covered, 2 partial, 1 not covered." A status without counts suggests that the comparison was not done.

If the document is too large to compare every item, say which were compared. The status is then NOT VERIFIED for the rest, never CONSISTENT for the whole.

## 2. Reviewing the author's RTM

A useful RTM links requirement → use case → design element → implementation → test case → test status.

| Check | Detect | Starting severity |
|---|---|---|
| Complete | Every FR, NFR and SR in the requirements chapter has a row | MAJOR for each group missing |
| No phantom rows | Every requirement ID in the RTM exists in the requirements chapter | MAJOR |
| Links resolve | Every use case, diagram, module and test ID exists | MAJOR |
| Links are true | Open each target and confirm that it concerns the requirement | MAJOR |
| Text matches | Requirement wording in the RTM equals the requirements chapter | MINOR; MAJOR if meaning differs |
| Status is true | RTM "Passed" agrees with the test table | CRITICAL if a failed or unrun core test is shown as passed; otherwise MAJOR |
| Granular | Not every requirement maps to the same one or two tests | MAJOR |
| Backward traceable | Every test and module serves a requirement | MINOR to MAJOR |

If there is no RTM, report MISSING only when the guideline requires it or the report promises it. Otherwise recommend one (SUGGESTION). In either case, perform checks C1, C5 and C6 yourself.

## 3. Reconstructing traceability

Build this in the review report, labelled **"Reviewer's reconstruction"** so that it is not mistaken for the author's evidence:

| Requirement | Use case | Design | API or module | Test | Reported status | Reviewer result |
|---|---|---|---|---|---|---|
| FR-01 | UC-01 | Fig. 8 | POST /auth/login | TC-01, TC-02 | Passed | COVERED |
| FR-07 | UC-05 | none found | none found | TC-11 (unrelated) | Passed | NOT COVERED |

Leave a cell as "none found" rather than guessing the link. The author may supply it.

## 4. What to compare in each check

| Check | Compare | Frequently missed |
|---|---|---|
| C1 Requirements ↔ use cases | Feature, actor, conditions, priority | Use cases for "Guest" when all FRs require login |
| C2 Use cases ↔ behaviour diagrams | Steps, order, actors, alternative flows, end state | Use case changed later, diagram not updated |
| C3 ER ↔ tables | See `database-design.md`, section 6 | Optional versus mandatory relationships |
| C4 Classes ↔ ER and schema | Persistent classes, attributes, multiplicity, enumerations | Status values differ between class, table and text |
| C5 API ↔ FRs | Operation, role, fields, validation rules | Endpoint allows a role that the FR excludes |
| C6 Requirements ↔ tests | See `software-testing.md`, section 8 | Threshold or role differs |
| C7 Tests ↔ RTM | ID, title, requirement, status | Renumbered tests after the RTM was written |
| C8 Risks ↔ plan | Mitigation tasks, dates, owners, risks that occurred | Delay described in the text, plan shows none |
| C9 Implementation ↔ architecture | Technologies, versions, layers, external services | Technology changed mid-project, one chapter not updated |
| C10 Objectives ↔ results ↔ conclusion ↔ abstract | Each objective and headline number | Objective quietly dropped |
| C11 Scope ↔ features | Exclusions, future work, implemented list | Feature both "implemented" and "future work" |
| C12 Names, roles, versions, numbers | Every inventory entry appearing more than once | Participant and test totals |
| C13 Security and privacy ↔ design | Hashing, roles, stored personal data, third parties, retention | Third-party service receiving personal data, not disclosed |

Read captions, screenshots, appendices and the abstract as well as the body: they are updated least often.

## 5. Legitimate differences

Do not report these as contradictions if the report explains them. If it does not, report the missing explanation (type MISSING, normally MINOR), not a contradiction.

- One requirement maps to several use cases, or the reverse.
- NFRs have no use case; they apply across the system.
- The conceptual model omits junction or technical tables.
- Service classes and DTOs have no table.
- Simple use cases have no sequence diagram. Selecting the important ones is good practice if stated.
- An iterative project records a changed design, with the change and its reason.

## 6. Worked example

Fictional excerpts:
- FR-04, p. 21: "The system shall allow **a student** to cancel a reservation **up to 24 hours** before it starts."
- UC-06, p. 30: Actor: **Student, Staff**. Precondition: reservation is active.
- API, p. 44: `DELETE /reservations/{id}`; role: authenticated user; errors: 401, 404.
- TC-09, p. 55: "Cancel reservation. Expected: cancelled. Status: Passed."
- RTM, p. 60: FR-04 → UC-06 → TC-09, Passed.

Every link in this RTM resolves, so an ID check alone would call it consistent. The content comparison shows:

| Comparison | Observation | Result |
|---|---|---|
| C1 | Staff can cancel in UC-06, but not in FR-04 | INCONSISTENT: author decides which is intended |
| C1 | The 24-hour rule is absent from UC-06 | INCONSISTENT |
| C5 | No error response for late cancellation, and no rule limiting cancellation to the owner | INCONSISTENT and MISSING |
| C6 | TC-09 never tests the 24-hour limit | PARTIAL |
| C7 | "Passed" is accurate for TC-09 but overstates FR-04 | Recommend "Partially verified" |

Root cause grouping: the 24-hour rule was not carried through UC-06, the API and TC-09. Report that once, as one MAJOR finding with three locations. The actor mismatch is a second finding. The missing ownership rule is a third, with its severity set using `security-review.md`.
