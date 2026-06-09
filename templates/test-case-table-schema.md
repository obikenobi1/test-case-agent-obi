# Test Case Table Schema

Every generated test-case `.xlsx` must use **these columns, in this order**. Put the column
names in row 1 (header), then one test case per row.

| Column | Purpose | Example |
|---|---|---|
| **Test Case ID** | Unique identifier | `TC-001` |
| **PRD Reference** | Which requirement / section this test covers (this is how we prove coverage) | `REQ-3.2 Login` |
| **Title / Scenario** | Short description of what is being tested | `Login with valid credentials` |
| **Type** | One of: `Functional`, `Negative`, `Edge`, `Boundary` | `Functional` |
| **Priority** | One of: `High`, `Medium`, `Low` | `High` |
| **Preconditions** | State that must exist before the test runs | `User account exists and is active` |
| **Test Steps** | Numbered, executable steps | `1. Open login page 2. Enter email 3. Enter password 4. Click Login` |
| **Test Data** | Inputs to use | `email: user@test.com / password: Valid123!` |
| **Expected Result** | Specific, verifiable outcome | `User lands on dashboard; session created` |
| **Status** | Left **blank** — the reviewer fills this in (Pass/Fail/Blocked) | *(empty)* |

## Rules

- **Coverage:** every requirement in the PRD must appear in the **PRD Reference** column of
  at least one row.
- **Depth:** don't only write `Functional` happy-path tests. Include `Negative` (invalid
  input), `Edge`, and `Boundary` cases.
- **Executable:** Test Steps must be concrete enough that someone else could follow them.
  Expected Result must be specific and checkable — not "it works".
- **Assumptions:** if a test depends on an assumption (because the PRD was unclear), note it
  in the Preconditions or Test Data cell, e.g. `ASSUMPTION: timeout = 30s`.
- **IDs:** sequential, zero-padded — `TC-001`, `TC-002`, …
