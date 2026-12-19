# ER Diagrams and Database Schemas

Use in Stage 4 and for checks C3, C4 and C13. Severities are starting points; the definitions in SKILL.md govern.

## 1. ER diagram

- Notation is named and consistent (Chen, Crow's Foot, UML). Mixed notation is MINOR, or MAJOR if cardinality becomes unclear.
- Every entity has a primary identifier. Weak entities show their owner.
- Each relationship has a name or clear meaning, and cardinality and participation at both ends.
- Read every relationship aloud in both directions: "A user makes zero or more reservations. A reservation belongs to exactly one user." Compare with the requirements.
- Attributes belong to the right entity; attributes of a relationship sit on it or on an associative entity.
- Many-to-many relationships are acceptable in a conceptual model and must be resolved by a junction table in the relational one.
- Isolated entities are explained.
- The level is stated: conceptual, logical or physical. A conceptual diagram without foreign keys is not wrong.

## 2. Tables

For each table, check name, purpose, columns, types, nullability, primary key, foreign keys, unique and check constraints, defaults.

| Problem | Why it matters | Starting severity |
|---|---|---|
| No primary key | Rows cannot be identified | MAJOR |
| Relationship with no foreign key | Integrity is not enforced, or the link cannot be stored | MAJOR |
| Foreign key type differs from the referenced key | Constraint fails in most systems | MAJOR |
| Password column named or described as plain text | Security defect or wrong documentation | CRITICAL if confirmed; otherwise ask |
| Money stored as floating point | Rounding errors | MAJOR if payments are in scope |
| Dates stored as text | Sorting and validation break | MINOR to MAJOR |
| Lists in one column ("1,4,7") | Violates first normal form; cannot be constrained | MAJOR |
| No unique constraint on a natural identifier such as e-mail | Duplicate accounts | MAJOR |
| Status as free text | Inconsistent values | MINOR; suggest a check, enum or lookup table |
| No deletion rule | Orphaned rows, or personal data that cannot be erased | MINOR to MAJOR |
| Inconsistent naming (`userId`, `user_id`) | Confusing, may indicate drift | MINOR |

## 3. Normalization

- If the report claims 3NF, test it. List functional dependencies for each suspicious table and look for partial dependencies (2NF) and transitive ones (3NF).
- Name the dependency: "In `orders`, `customer_city` depends on `customer_id`, not on `order_id`." "Not normalised" alone is not a finding.
- Values copied deliberately, such as price at time of purchase, are history rather than redundancy. Ask for an explanation instead of marking an error.
- Deliberate denormalization needs a reason.

## 4. Integrity and behaviour

- Business rules in the requirements are enforced somewhere: constraint, transaction or application code. "No double booking" needs a described mechanism, including concurrent requests.
- Operations that change several tables are described as transactions.
- Indexes, if discussed, match real queries. Do not demand them for small datasets.
- Backup and migration claims are supported.

## 5. Non-relational databases

- Document stores: collections, document shape, embedding versus referencing, and validation are described. An ER diagram may express the concept, but the mapping to collections must be explained.
- Do not apply normal forms mechanically. Ask how duplicated data stays consistent.
- Security rules are described when clients access the store directly.
- Claims such as "NoSQL is faster" need evidence for this workload.

## 6. Check C3: ER diagram against tables

Build one row per entity, relationship and attribute:

| Item | ER diagram (figure, page) | Table description (table, page) | SQL or ORM, if supplied | Result |
|---|---|---|---|---|
| User.email | attribute, unique | `VARCHAR(255)`, no constraint stated | `UNIQUE` | INCONSISTENT |
| Student to Course (M:N) | shown | no junction table | not supplied | INCONSISTENT |

Compare names, keys, types, cardinality, optionality and junction tables. Then reverse the direction: tables that appear in no diagram.

Legitimate differences: junction tables, audit columns, framework tables and surrogate keys may be absent from a conceptual diagram. If the report does not explain them, report the missing explanation (type MISSING, normally MINOR), not a contradiction.

## 7. Requirements against data

- Every FR that stores or displays something has a column to hold it. "Users can rate events" with no rating column or table is CRITICAL if the feature is core, otherwise MAJOR.
- Columns no requirement or feature uses may be leftovers: ask.
- Role and permission data support the roles in the use cases (check C12).
- Personal data columns match the privacy section (check C13): list each, its purpose, and its retention or deletion rule.
