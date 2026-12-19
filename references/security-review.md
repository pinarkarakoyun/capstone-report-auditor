# Security and Privacy Review

Use in Stage 4 and for check C13. Severities are starting points; the definitions in SKILL.md govern.

This is a review of documentation. Do not attack, scan or log in to the running system. Conclusions take the form "the report describes" or "the report does not describe", unless code was supplied and read.

## Contents
1. Separating claims from controls
2. Authentication and passwords
3. Sessions and tokens
4. Authorization
5. Input validation and injection
6. Sensitive data
7. Privacy: GDPR and KVKK
8. Wording

## 1. Separating claims from controls

| Level | Example | How to treat it |
|---|---|---|
| Claim | "The system is secure" | UNSUPPORTED |
| Named control | "Passwords are hashed" | Ask for algorithm and parameters |
| Specified control | "Argon2id through library X with parameters Y" | Check against schema and code |
| Verified control | Code or test result supplied and read | May be described as evidenced, within its limits |

If the report uses the OWASP Top 10, it must name the edition, since categories change between editions, and discuss each category in relation to this system. A copied list with no project-specific content is MAJOR.

## 2. Authentication and passwords

- Passwords are hashed with a slow, salted password hashing function: Argon2id, scrypt, bcrypt or PBKDF2, with parameters. Plain text or reversible storage is CRITICAL. MD5, SHA-1 or a single unsalted SHA-256 is CRITICAL if passwords are real users', otherwise MAJOR.
- "Passwords are encrypted" usually means hashed. Treat it as a terminology error (MINOR) if the design shows hashing, and as a question if it does not.
- "bcrypt encryption", "Base64 encryption" and "JWT encryption" are wrong descriptions. Base64 is encoding, and a standard signed JWT can be read by anyone who holds it.
- Login errors do not reveal whether an account exists. Repeated attempts are limited.
- Password reset uses a random, expiring, single-use token. Sending the old password by e-mail is CRITICAL because it shows recoverable storage.
- For delegated login (OAuth 2.0, OpenID Connect, university SSO): OAuth 2.0 is for authorization, OpenID Connect adds authentication. State which provider data is received and stored.

## 3. Sessions and tokens

- Expiry, renewal, logout and invalidation are described.
- JWT: signing algorithm, key storage, lifetime and claims. No sensitive data in the payload. If logout is claimed to end access immediately, ask how issued tokens are revoked.
- Browser storage choice is justified: `localStorage` is readable by injected scripts; cookies need `HttpOnly`, `Secure`, `SameSite` and CSRF consideration.
- The session identifier changes after login.
- Tokens do not appear in URLs, logs or screenshots.

## 4. Authorization

- A role and permission matrix exists, or can be built from the report. Build it and compare use cases, endpoints and interface (check C12).
- Checks happen on the server. "The button is hidden from ordinary users" is not access control: MAJOR, or CRITICAL if it is the only protection for sensitive functions.
- Ownership is checked as well as role: can user A open `/orders/17` belonging to user B? An undescribed rule is MISSING; do not claim the vulnerability exists without seeing the code.
- Administrator accounts are created by a described route. Public registration with a selectable admin role is CRITICAL.
- Users receive only the permissions they need.

## 5. Input validation and injection

- Validation is done on the server; client-side validation only helps usability.
- **SQL injection:** parameterised queries, or an ORM used without concatenated raw SQL. "Special characters are filtered" is a weak main defence. NoSQL queries need the same question.
- **Cross-site scripting:** output is encoded for its context, and any bypass of framework escaping is explained.
- **CSRF:** considered when authentication relies on cookies.
- **File upload:** type, size, name, storage location and access are controlled.
- **External URLs and AI models:** user-controlled URLs, prompts and model output are treated as untrusted where they exist.
- Error messages do not expose stack traces, queries or paths.
- Dependencies and secrets: versions recorded, secrets kept out of source code and the report.

## 6. Sensitive data

Create this inventory. It is the most productive step in the security review:

| Data | Where collected | Where stored | Who can see it | Sent to third parties | Purpose stated | Retention or deletion |
|---|---|---|---|---|---|---|

- Fill it from forms, screenshots, schema, API and logs, then compare with the privacy section.
- Encryption in transit (TLS) and at rest are separate claims, each needing its own evidence.
- "Anonymous" data that can be linked back through an ID, e-mail or combination of fields is pseudonymous at best. Wrong use of the term is MAJOR.
- Test data and screenshots contain no real persons' data without permission.
- Location, health, biometric, student and children's data need specific treatment in the report.

## 7. Privacy: GDPR and KVKK

Decide first whether the topic applies. GDPR is Regulation (EU) 2016/679. KVKK is Turkish Law No. 6698 on the Protection of Personal Data; the abbreviation is also used for the authority, so the report should make its meaning clear. They are separate laws: do not use the names interchangeably or assume that meeting one meets the other. Where neither applies, use the law the author or university identifies.

| Concept | GDPR | KVKK |
|---|---|---|
| Decides purposes and means | Controller | Veri sorumlusu |
| Processes on the controller's behalf | Processor | Veri işleyen |
| Person concerned | Data subject | İlgili kişi |
| Legal grounds | Art. 6 | Art. 5 |
| Special categories | Art. 9 | Özel nitelikli kişisel veri, Art. 6 |
| Information to the person | Arts. 13–14 | Aydınlatma yükümlülüğü, Art. 10 |
| Rights of the person | Arts. 15–22 | Art. 11 |
| Erasure | Art. 17 | Silme, yok etme, anonim hâle getirme, Art. 7 |
| Security | Art. 32 | Art. 12 |
| Transfers abroad | Chapter V | Art. 9 |

Common errors:
- **Consent as the only legal ground.** Both laws have others. Consent must be freely given, specific and informed.
- **Privacy notice confused with consent.** The notice (aydınlatma metni) informs; explicit consent (açık rıza) agrees. Combining them in one checkbox deserves a finding.
- **Rights with no mechanism.** If the report promises access or deletion, the requirements, API and schema need a way to do it.
- **Unacknowledged transfers.** Cloud hosting, analytics, maps, e-mail and AI services may send data abroad.
- **Outdated provisions.** KVKK was amended in 2024, including its rules on special categories and transfers abroad. Recommend checking the current official text. Verify any article number before adding it to the author's document.
- **VERBİS** (the Turkish controllers' registry) mentioned without saying whether registration or an exemption applies. Refer this question to the university or a legal adviser.

## 8. Wording

Never conclude that a system "is GDPR compliant" or "is KVKK compliant", and flag the report for claiming it without a legal assessment (UNSUPPORTED, usually MAJOR).

| Report says | Suggest |
|---|---|
| "The system is fully KVKK compliant." | "The design takes the following KVKK principles into account: `[AUTHOR: measures actually implemented]`. No legal compliance assessment was carried out." |
| "SQL injection is impossible." | "Database access uses parameterised queries, which mitigates SQL injection.", if the code or design shows it |
| "Data is completely safe." | Name the controls, what they protect against, and the remaining risks |
