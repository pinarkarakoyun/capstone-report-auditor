# Architecture, UML, API and Implementation

Use in Stage 4. Severities are starting points; the definitions in SKILL.md govern. Look at every diagram image. If you cannot, its checks are NOT VERIFIED.

## Contents
1. Checks for every diagram
2. Architecture
3. Activity diagrams
4. Sequence diagrams
5. Class diagrams
6. Other UML diagrams
7. API specifications
8. Implementation descriptions

## 1. Checks for every diagram

1. Transcribe it first: list its elements and connections. Compare that list, not your impression.
2. The notation is named and used correctly (UML 2.x, C4, BPMN, Crow's Foot, Chen). Informal notation is acceptable with a legend.
3. The type matches the caption. A flowchart called an activity diagram, or a screen map called a sequence diagram, is MAJOR.
4. The text explains the decisions shown rather than narrating the boxes.
5. Names match the rest of the report exactly.
6. The diagram was not left at proposal stage while the text describes a later design.
7. Auto-generated diagrams are legible and limited to what matters.

## 2. Architecture

- The style is named and the diagram supports it. "Microservices" drawn as one server with one database is INCONSISTENT, MAJOR.
- Distinguish layers (logical) from tiers (physical). MVC is a presentation-level pattern, not a synonym for three-tier architecture.
- Every component has a responsibility; every arrow has a direction and, between processes, a protocol.
- External services are shown: authentication provider, maps, e-mail, payment, AI models.
- Clients do not connect directly to the database unless the platform is designed for it (for example Firebase or Supabase); then access rules must be described.
- Trust boundaries are visible where sensitive data crosses them.
- Deployment is described as actually done. "Deployed to the cloud" needs a provider or environment.
- Quality attributes link to decisions: if scalability is claimed, which decision provides it, and was it tested?
- At least one alternative is discussed for major decisions.

**Check C9:** list technologies and components from the architecture, implementation, system requirements and deployment sections. Compare the four lists. Include source code such as `package.json`, `pom.xml` or `requirements.txt` when supplied.

## 3. Activity diagrams

- One initial node and at least one final node; every path ends or loops deliberately.
- Decision branches have guards that are exclusive and complete: `[valid]` and `[invalid]`.
- Fork and join bars show parallel work, not decisions. Forked paths are joined where synchronisation is needed.
- Swimlanes name real roles or components, and each action is in the lane of whoever performs it.
- Nodes are actions (verbs), not states or screens.
- Alternative flows from the use case appear (check C2).

## 4. Sequence diagrams

- Each diagram names the use case it realises.
- Lifelines are actors, components or objects that exist in the architecture or class diagram.
- Messages are operations with direction; replies are dashed. Time runs downward.
- `alt`, `opt` and `loop` fragments carry guards. A login diagram with only the successful path is MAJOR if the use case defines failures.
- Layers are respected: if the architecture has an API, the interface does not query the database directly.
- Security steps appear where the text claims them, such as token validation before access to protected data.
- Messages correspond to class operations and API endpoints.

**Check C2 procedure:** number the use case steps. Mark each with the message or action that realises it. Unmatched steps and unmatched messages are both candidates for findings.

## 5. Class diagrams

- Classes have meaningful attributes with types and operations with behaviour. Classes holding only getters and setters in a supposed domain model are a SUGGESTION.
- Relationships are correct:

| Relation | Meaning | Common error |
|---|---|---|
| Association | Knows or uses over time | Missing multiplicity |
| Aggregation (hollow diamond) | Whole and part, part can exist alone | Used for every association |
| Composition (filled diamond) | Part belongs to one whole and normally ends with it | Diamond on the wrong end |
| Generalization (hollow triangle) | Is a kind of | Used for roles that change at runtime |
| Realization (dashed, hollow triangle) | Implements an interface | Drawn as generalization |
| Dependency (dashed arrow) | Uses temporarily | Drawn as association |

- Multiplicities exist and agree with the ER diagram (check C4).
- Foreign key fields that duplicate an association suggest a database diagram drawn as a class diagram.
- Check C4 differences can be legitimate (inheritance mapping, DTOs, services). Expect an explanation, not identical diagrams.

## 6. Other UML diagrams

- **State machine:** models one object; transitions carry event, guard and action. States match the status values in the schema.
- **Component:** shows provided and required interfaces and agrees with the architecture.
- **Deployment:** nodes are hardware or execution environments, artifacts are placed on them, and communication paths name protocols.
- **Data flow (not UML):** processes, stores and external entities balance between levels; no data store connects directly to another.

Do not require every diagram type. Recommend one only if it would answer a question the report leaves open.

## 7. API specifications

Expect for each endpoint: method, path, purpose, authentication and role, parameters, request body, success response, error responses and related FR.

- **Method semantics:** GET does not change state; PUT and DELETE are idempotent; POST creates or triggers.
- **Paths** are consistent nouns: `/reservations/{id}`, not a mix of `/getReservation` and `/reservations`. MINOR in a working system.
- **Status codes:** 201 for creation, 400 or 422 for invalid input, 401 for unauthenticated, 403 for forbidden, 404 for not found, 409 for conflict. Returning 200 for errors is worth a finding.
- Collections describe paging or a limit.
- Request and response fields match schema columns, types and required flags.
- Responses do not expose password hashes or other users' personal data.
- No passwords, tokens or personal data in query strings.
- GraphQL, gRPC or event-based projects: apply the same questions to operations, messages or topics.

**Check C5:** build a table of FR against endpoints. Some FRs legitimately have none (client-only behaviour, scheduled jobs); the report should say so. An endpoint without an FR is either an undocumented feature or leftover code: ask which.

## 8. Implementation descriptions

- Explains how important parts work and why, rather than listing tools or copying tutorials.
- Code excerpts are short, captioned, explained and relevant. Long listings belong in an appendix.
- Code as screenshots is MINOR: it cannot be searched or read easily.
- Excerpts contain no keys, passwords or connection strings. A live secret is CRITICAL: recommend rotating it, and do not repeat it.
- Excerpts agree with the text. A report claiming parameterised queries beside concatenated SQL is INCORRECT and at least MAJOR.
- Third-party code, templates, generated code and AI models are acknowledged as the guideline requires.
- Screenshots show the described feature and agree with its roles and labels.
- The text distinguishes implemented, partly implemented and planned.

| Evidence | Supports |
|---|---|
| Feature mentioned in a requirement or design | Intention only |
| Mock-up or Figma image | Design only |
| Code excerpt or screenshot | That the part exists; not that it works in every case |
| Recorded test with actual result | Behaviour under the tested conditions |
| Source you ran yourself | What you observed; say that you ran it |
