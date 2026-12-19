# Software Testing and Evaluation

Use in Stage 4 and for check C6. Severities are starting points; the definitions in SKILL.md govern.

ISO/IEC/IEEE 29119 is the current software testing series and superseded IEEE 829. Suggest it as a reference; do not require conformance.

## 1. Three questions first

1. **Was it run?** Look for actual results, dates, environment, tool output. A table containing only expected results is a test plan.
2. **Could it fail?** Each test needs a specific expected result. "Works correctly" cannot fail.
3. **What does it prove?** Compare the conclusion drawn with what was exercised.

Never convert a plan into a result. If the report says "all tests passed" without records, the type is UNSUPPORTED. Severity is CRITICAL when the project's main conclusion rests on it, otherwise MAJOR.

## 2. Test case fields

ID, title, level, related requirement, preconditions, input data, steps, expected result, actual result, status, and the date and environment (these two may be stated once for the suite).

| Weak | Better |
|---|---|
| Input: "wrong password" | Registered user, incorrect password, third attempt |
| Expected: "error" | HTTP 401, message "Invalid e-mail or password", no session created |
| Actual: "passed" | The observed response, then the status in its own column |

The "better" wording illustrates specificity. Use the report's own specified behaviour; do not import these values.

Actual results that copy the expected text word for word in every row deserve a question to the author, not an accusation.

## 3. Test levels

| Level | Exercises | Evidence expected | Often mislabelled |
|---|---|---|---|
| Unit | One function or class, dependencies isolated | Framework, number of tests, report or excerpt | Manual clicking described as unit testing |
| Integration | Interaction between components, such as API with database | Endpoints or interfaces covered, test data, environment | API tests with everything mocked |
| System | Complete application against requirements | Scenarios linked to FRs and NFRs | Demonstration screenshots |
| Acceptance | Fitness for users or client, against agreed criteria | Who accepted, criteria, outcome | Developers testing their own work |

- Wrongly named levels are INCORRECT, usually MAJOR because they overstate verification.
- Not every project needs every level. Require those the report claims, the guideline demands, or the risk justifies.

## 4. Coverage

- Each implemented FR has at least one positive test, and a negative test where input or permission matters.
- Boundary values are tested for limits: at, just below and just above.
- Each role is tested for what it may not do, not only for what it may.
- Exception flows in the use cases have tests.
- Code coverage figures name the tool and metric (line, branch). High coverage does not show correct behaviour.
- Defects found, fixed and remaining are reported. A 100% pass rate with no defects is possible; recommend describing the defects found during development.

## 5. NFR testing

- **Performance:** tool, hardware, network, data volume, concurrent users, duration, and percentiles as well as the mean. Measurements on localhost do not show production performance.
- **Security:** state what was tested, with which tool and scope. A clean scan is not proof of security.
- **Usability:** number and profile of participants, tasks, instrument, results. SUS has ten items and gives a 0–100 score; recalculate it if raw data is supplied. Small samples support observations, not general claims.
- **Compatibility:** exact browsers, devices and versions.
- **Accessibility:** name the standard and level, such as WCAG 2.2 AA, and the method. Automated tools find only part of the issues.

Compare the target and conditions in the NFR with those in the test. Testing 50 users against a 500-user requirement does not verify it: INCONSISTENT, MAJOR.

## 6. Machine learning and data projects

- Metrics suit the problem: accuracy alone misleads on imbalanced classes.
- The test set is separate and was not used for tuning. Leakage is CRITICAL if headline results depend on it.
- A baseline is given, and the conditions for comparison are equal.
- Recalculate precision, recall, F1 and accuracy from the confusion matrix.
- Variation across runs or folds is reported, or its absence stated as a limitation.

## 7. Arithmetic checks

- Passed, failed and blocked add up to the total, in table, text, abstract and conclusion.
- Averages and percentages recompute from the data shown.
- Test IDs are unique and match the RTM (check C7).
- Test dates fit the project plan.

## 8. Check C6: requirements against tests

1. For each FR and NFR, find tests by ID and then by content. IDs may be wrong.
2. Read the test. Does it exercise the behaviour, condition and threshold in the requirement?
3. Record: COVERED, PARTIAL (say what is missing), NOT COVERED, or NOT EXECUTED (planned only).
4. Reverse: tests that map to no requirement show an undocumented feature or a wrong ID.

COVERED means a relevant test is documented. Add the reported status separately, so that coverage is not read as success.
