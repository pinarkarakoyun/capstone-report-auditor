# Requirements, Use Cases, Risk and Planning

Use in Stage 4. Severities are starting points; the definitions in SKILL.md govern.

Standards to name when relevant: ISO/IEC/IEEE 29148 (requirements engineering; it superseded IEEE 830) and ISO/IEC 25010 (quality model; the 2023 edition revised the 2011 characteristics). Citing IEEE 830 is not an error if the guideline requires it; otherwise suggest the current standard.

## Contents
1. Every requirement
2. Functional requirements
3. Non-functional requirements
4. System requirements
5. Use cases
6. Risk analysis
7. Project planning and Gantt chart

## 1. Every requirement

Test each requirement separately. Sampling is acceptable only if you state the sample.

| Quality | Question | Failure example |
|---|---|---|
| Identified | Unique, stable ID? | Two FR-05 entries |
| Atomic | One testable behaviour? | "Users can register, log in and reset passwords" |
| Unambiguous | Would two developers build the same thing? | "The system should be easy to use" |
| Verifiable | Can a test return pass or fail? | "Pages load quickly" |
| Necessary | Does it serve an objective? | Feature unrelated to any stated goal |
| Solution-free | States what, not how, unless it is a real constraint | "Use a red button to delete" |
| Feasible | Within the project's means? | "Support 10 million concurrent users", never tested |
| Consistent | No conflict with another? | "Guests can post" and "only members can post" |

Also check:
- One obligation keyword used consistently ("shall", or its equivalent in the report's language), with "should" reserved for optional items.
- Priorities use a defined scale. If everything is "High", the scale carries no information (MINOR).
- Requirements come from a described source: interviews, survey, observation, analysis of existing systems. No source is MAJOR when the report claims to be user-centred.

## 2. Functional requirements (FR)

- Form: actor, action, object, condition. "The system shall allow a registered student to cancel a reservation up to 24 hours before its start time."
- Look for what is commonly missing: registration, login, logout, password reset, role management, edit and delete operations, search, empty and error states, notifications, administration. Report a gap only if other sections imply the function, for example a screenshot of a page that no FR covers.
- Create, read, update and delete are considered for each main entity; a deliberate omission is stated.
- FRs that were not implemented are marked as such.

## 3. Non-functional requirements (NFR)

A useful NFR has an attribute, a metric, a target, and conditions.

| Weak | Measurable form (values must come from the author) |
|---|---|
| "The system shall be fast" | "95% of search requests shall complete within `[value]` seconds with `[N]` concurrent users" |
| "The system shall be secure" | Separate requirements for hashing, transport encryption, session expiry, access control |
| "The system shall be available 24/7" | "Monthly availability of at least `[value]`%, excluding planned maintenance" |
| "The system shall be user-friendly" | "Mean SUS score of at least `[value]` from at least `[N]` target users" |

- ISO/IEC 25010 can reveal overlooked attributes. Do not require every characteristic.
- A target no student project could demonstrate, such as 99.99% availability without monitoring, is UNSUPPORTED. Suggest a testable target or label it a design goal.
- A functional requirement listed as an NFR, or the reverse, is MINOR.

## 4. System requirements (SR)

"SR" has several meanings: system-level requirements derived from user needs, hardware and software prerequisites, or security requirements. Find the report's own definition first. No definition is MINOR; mixed meanings are MAJOR.

- Prerequisites give minimum versions, operating systems, browsers, devices and external services.
- Versions agree with the implementation chapter (check C12).
- Derived SRs trace up to a user need or FR, and do not just repeat the FR in other words.

## 5. Use cases

### Descriptions
Expect ID, name (verb and object), primary actor, preconditions, trigger, main flow, alternative and exception flows, postconditions and related FRs.

- Steps alternate between actor and system and describe intent, not screen layout.
- Preconditions are states ("the user is logged in"), not actions.
- Postconditions follow from the main flow.
- Exceptions cover the failures that matter: invalid input, no permission, not found, conflict, external service down. No exception flows in any use case is MAJOR.

### Diagrams
- Actors are outside the system boundary; use cases are inside.
- Actors are roles or external systems, not "Database" or an internal module.
- `<<include>>` points from the base to the always-executed use case. `<<extend>>` points from the optional use case to the base. Reversed arrows are the most common error (MINOR, or MAJOR if behaviour is misrepresented).
- Use cases are goals. "Click button" and "Enter password" are steps.
- No flow arrows between use cases: the diagram does not show order.
- Every oval has a description, and every description has an oval. Actor names match in both.

## 6. Risk analysis

- Each risk is an uncertain event with cause and consequence: "If the map API changes its pricing, location search stops working." "Database" is not a risk.
- Probability and impact scales are defined. Recalculate every score and check that the ranking follows it.
- Mitigation lowers probability or impact before the event; contingency says what to do after. High risks need both, plus an owner.
- Covers more than technical risks: schedule, team, data, legal and ethical, third-party services.
- Generic lists with nothing specific to the project are MAJOR.
- The final report says which risks occurred and how they were handled.

## 7. Project planning and Gantt chart

- Tasks cover the whole work: analysis, design, implementation, testing, documentation.
- Dates are valid. Dependencies hold: tests do not finish before the feature exists, unless the process explains it.
- Durations, milestones and sprint dates agree between chart, text and report date.
- Testing has realistic time rather than only the final days.
- Work packages name responsible people; names match the team list and any contribution statement.
- The final report compares plan with actual progress. A chart identical to the proposal, with no comment, is MINOR.
- Check C8: each high-risk mitigation appears as a task, or the text explains why none is needed.
- Cost or effort estimates show their method, and the totals add up.
