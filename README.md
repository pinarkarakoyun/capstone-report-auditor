# capstone-report-auditor

**English** | [Türkçe](README.tr.md)

A [Claude Code](https://claude.com/claude-code) skill that reviews graduation project, capstone, thesis and technical reports in computer science, computer engineering, software engineering and IT.

It works through a fixed review process instead of giving general comments, and it is strict about evidence: every finding names a location, explains why it matters and says what to do next.

## What it checks

- **Guideline:** does the report contain what your university asks for?
- **Consistency:** do requirements, use cases, diagrams, database tables, API endpoints, tests and the traceability matrix agree with each other?
- **Technical content:** requirements, UML, ER diagrams, database design, API, testing, security and privacy, sustainability claims
- **Academic writing and references:** structure, argument, citations and IEEE style

## What you get

1. A review report with numbered findings, ordered by severity (CRITICAL, MAJOR, MINOR, SUGGESTION)
2. Only if you ask for it: a corrected copy and a log of every change. The original file is never edited.

## Install

```bash
git clone https://github.com/pinarkarakoyun/capstone-report-auditor.git ~/.claude/skills/capstone-report-auditor
```

Then start a new Claude Code session.

## Use

Give Claude two files:

1. **Your report**, as a Word or PDF file. If you write in Google Docs, the easiest way is to download it as Word or PDF first.
2. **Your university's guideline**, template or rubric. This is optional. Without it, the report is reviewed against general academic practice, and the review says so.

You can also add source code, test results or an API definition. The skill can then compare the report with them.

```text
Review my graduation project report. The guideline is in guideline.pdf.
```

The skill reviews first and changes nothing. If you then ask for corrections, it works on a copy. To limit the scope:

```text
Check only the references in my thesis.
```

## Limits

- It reviews the document. It does not prove that the software works.
- It is not a plagiarism check, a penetration test, a legal compliance assessment or a grade prediction.
- It is told not to invent features, test results or references, but Claude can make mistakes. Check the findings yourself before you change your report.
- Follow your university's rules on using AI tools.

## Files

| Path | Content |
|---|---|
| `SKILL.md` | The review process, severity levels and finding format |
| `references/` | Checklists for each topic, read only when the report needs them |
| `templates/` | Templates for the review report and the correction log |

## License

[MIT](LICENSE)
