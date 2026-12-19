<!-- TEMPLATE INSTRUCTIONS: remove every HTML comment before delivery.
Replace every {{placeholder}}. Keep all section headings; if a section has no content, say why in one sentence.
Write full findings once, in the severity sections. Later sections summarise and refer to finding IDs.
"[AUTHOR: ...]" marks information only the author can supply and stays in the delivered report. -->

# Review Report: {{report title}}

| | |
|---|---|
| **Document reviewed** | {{file name, version or date}} |
| **Document type** | {{undergraduate capstone / graduate thesis / technical report}} |
| **Review date** | {{YYYY-MM-DD}} |
| **Review round** | {{1, 2, ...}} |
| **Scope of review** | {{full report, or the parts requested}} |
| **Guideline applied** | {{university guideline and version, or "None supplied; general academic and software engineering practice applied"}} |
| **Supporting material** | {{source code, rubric, appendices, or "none"}} |

## 1. Executive Summary

<!-- 5-8 sentences a supervisor could read alone: what the project is, the overall judgement, the two or three problems that matter most, the main strengths with their locations, and the first thing to fix. -->

{{summary}}

| Severity | Count |
|---|---|
| CRITICAL | {{n}} |
| MAJOR | {{n}} |
| MINOR | {{n}} |
| SUGGESTION | {{n}} |

## 2. Overall Assessment

<!-- Ratings: Strong / Adequate / Needs work / Insufficient / Not assessed. These are not grades. Every rating has a reason with a location or finding ID. -->

| Area | Rating | Reason |
|---|---|---|
| Structure and completeness | {{rating}} | {{reason}} |
| Academic writing and argument | {{rating}} | {{reason}} |
| Requirements and use cases | {{rating}} | {{reason}} |
| Architecture and design | {{rating}} | {{reason}} |
| Database | {{rating}} | {{reason}} |
| Implementation description | {{rating}} | {{reason}} |
| Testing and results | {{rating}} | {{reason}} |
| Cross-section consistency | {{rating}} | {{reason}} |
| Security and privacy | {{rating}} | {{reason}} |
| References | {{rating}} | {{reason}} |

### Review coverage and limitations

- **Read in full:** {{pages or sections}}
- **Figures viewed:** {{n of N, with the numbers of any not viewed}}
- **Not readable or not supplied:** {{items}}
- **References looked up:** {{n of N}}
- This review covers documentation. It does not prove that the software works, and it is not a legal compliance assessment, penetration test, plagiarism check or grade prediction.

## 3. Critical Findings

<!-- Repeat the block for each finding. If there are none, write "No critical findings." -->

#### F-{{001}}: {{short title naming the defect}}
- **Severity:** CRITICAL
- **Type:** {{INCORRECT / INCONSISTENT / MISSING / UNSUPPORTED}}
- **Location:** {{section, page, and figure, table or requirement ID}}
- **Description:** {{what the document says or omits, quoting it where useful}}
- **Why it matters:** {{consequence for this report}}
- **Recommended correction:** {{exact wording, item to add, or decision to make}}
- **Fix owner:** {{EDITOR / AUTHOR DECISION / AUTHOR EVIDENCE}}

## 4. Major Findings

<!-- Same block, Severity: MAJOR. -->

{{findings, or "No major findings."}}

## 5. Minor Findings

<!-- Same block, Severity: MINOR. Group repeated defects into one finding with a table of locations. -->

{{findings, or "No minor findings."}}

### Suggestions

<!-- Same block, Severity: SUGGESTION, Type: RECOMMENDATION. These are optional. -->

{{suggestions, or "No suggestions."}}

## 6. Academic Writing Review

| Aspect | Assessment | Findings |
|---|---|---|
| Language and style | {{assessment}} | {{IDs}} |
| Logical flow and coherence | {{assessment}} | {{IDs}} |
| Introduction, problem and objectives | {{assessment}} | {{IDs}} |
| Literature review and related work | {{assessment}} | {{IDs}} |
| Methodology | {{assessment}} | {{IDs}} |
| Results and discussion | {{assessment}} | {{IDs}} |
| Conclusion and future work | {{assessment}} | {{IDs}} |
| Figure and table numbering | {{assessment}} | {{IDs}} |
| Terminology | {{assessment}} | {{IDs}} |

## 7. Technical Review

| Aspect | Assessment | Findings |
|---|---|---|
| Functional requirements | {{assessment}} | {{IDs}} |
| Non-functional requirements | {{assessment}} | {{IDs}} |
| System requirements | {{assessment}} | {{IDs}} |
| Use cases | {{assessment}} | {{IDs}} |
| Architecture | {{assessment}} | {{IDs}} |
| UML, activity, sequence and class diagrams | {{assessment}} | {{IDs}} |
| ER diagram and schema | {{assessment}} | {{IDs}} |
| API specification | {{assessment}} | {{IDs}} |
| Implementation | {{assessment}} | {{IDs}} |
| Unit, integration, system and acceptance tests | {{assessment}} | {{IDs}} |
| Risk analysis | {{assessment}} | {{IDs}} |
| Project planning and Gantt chart | {{assessment}} | {{IDs}} |

### Sustainability claims

<!-- If there are none and none are required, write "Not applicable" with the reason. -->

| Claim | Location | Class as written | Class supported by evidence | Findings |
|---|---|---|---|---|
| {{quoted claim}} | {{location}} | {{MEASURED / ESTIMATED / EXPECTED / THEORETICAL}} | {{class}} | {{IDs}} |

## 8. Cross-Section Consistency

<!-- Status: CONSISTENT / INCONSISTENT / NOT VERIFIED / NOT APPLICABLE. CONSISTENT requires the number of items compared. The other statuses require finding IDs or a reason. -->

| Check | Compared | Items compared | Status | Findings or reason |
|---|---|---|---|---|
| C1 | Requirements ↔ use cases | {{n ↔ n}} | {{status}} | {{IDs or reason}} |
| C2 | Use cases ↔ sequence and activity diagrams | {{n ↔ n}} | {{status}} | {{IDs or reason}} |
| C3 | ER diagram ↔ database tables | {{n ↔ n}} | {{status}} | {{IDs or reason}} |
| C4 | Class diagram ↔ ER diagram and schema | {{n ↔ n}} | {{status}} | {{IDs or reason}} |
| C5 | API endpoints ↔ functional requirements | {{n ↔ n}} | {{status}} | {{IDs or reason}} |
| C6 | FR and NFR ↔ test cases | {{n ↔ n}} | {{status}} | {{IDs or reason}} |
| C7 | Test cases ↔ RTM | {{n ↔ n}} | {{status}} | {{IDs or reason}} |
| C8 | Risk analysis ↔ project plan | {{n ↔ n}} | {{status}} | {{IDs or reason}} |
| C9 | Implementation ↔ architecture | {{n ↔ n}} | {{status}} | {{IDs or reason}} |
| C10 | Objectives ↔ results ↔ conclusion ↔ abstract | {{n}} | {{status}} | {{IDs or reason}} |
| C11 | Scope and limitations ↔ features | {{n}} | {{status}} | {{IDs or reason}} |
| C12 | Roles, names, versions and numbers | {{n}} | {{status}} | {{IDs or reason}} |
| C13 | Security and privacy ↔ schema, API and implementation | {{n}} | {{status}} | {{IDs or reason}} |

### Requirement traceability (reviewer's reconstruction)

<!-- "none found" is a valid entry. Never guess a link. -->

| Requirement | Use case | Design | API or module | Test | Reported status | Reviewer result |
|---|---|---|---|---|---|---|
| {{FR-01}} | {{UC}} | {{figure}} | {{endpoint}} | {{TC}} | {{status in report}} | {{COVERED / PARTIAL / NOT COVERED / NOT EXECUTED}} |

## 9. Security and Privacy

<!-- Say "the report describes", not "the system has", unless code was read. No compliance conclusions. -->

| Topic | What the report describes | Gap | Findings |
|---|---|---|---|
| Authentication | {{text}} | {{text}} | {{IDs}} |
| Password storage | {{text}} | {{text}} | {{IDs}} |
| Sessions and tokens | {{text}} | {{text}} | {{IDs}} |
| Authorization and access control | {{text}} | {{text}} | {{IDs}} |
| Input validation and SQL injection | {{text}} | {{text}} | {{IDs}} |
| Sensitive data handling | {{text}} | {{text}} | {{IDs}} |
| Privacy, GDPR or KVKK terminology | {{text}} | {{text}} | {{IDs}} |

## 10. References

- **Style required or followed:** {{style}}
- **Entries:** {{n}}. **Cited in text:** {{n}}. **Cited but not listed:** {{numbers}}. **Listed but not cited:** {{numbers}}

<!-- List every MISMATCH and NOT FOUND entry. VERIFIED and NOT CHECKED may be given as ranges. -->

| Reference | Status | Detail |
|---|---|---|
| {{[n]}} | {{VERIFIED / MISMATCH / NOT FOUND / NOT CHECKED}} | {{what differs, or where searched}} |

## 11. Recommended Action Plan

<!-- Order by dependency as well as severity: settle requirements before fixing the RTM and tests that depend on them. Use the same Fix owner labels as the findings. -->

| Order | Action | Findings resolved | Fix owner | Depends on |
|---|---|---|---|---|
| 1 | {{action}} | {{IDs}} | {{owner}} | {{none or order number}} |

## 12. Unresolved Questions

<!-- Questions only the author, supervisor or university can answer. Each names the finding it unblocks. -->

| No. | Question | Why it is needed | Findings |
|---|---|---|---|
| Q1 | {{question}} | {{reason}} | {{IDs}} |

---

*The original document was not modified. Corrections are applied to a copy, and only at the author's explicit request.*
