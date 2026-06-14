# Test Case Evaluation — login-page-prd

- **Graded run:** `login-page-prd__testcases__2026-06-14.xlsx` + `login-page-prd__notes__2026-06-14.docx`
- **PRD:** `input/login-page-prd.txt`
- **Rubric:** `evals/rubric.md`
- **Date:** 2026-06-14

## Scores

| # | Criterion | Score (0/1/2) | Justification |
|---|-----------|---------------|---------------|
| 1 | Coverage | 2 | Every PRD requirement REQ-2.1.1→REQ-3.5 and AC-1→AC-4 appears in the `PRD Reference` column of ≥1 row (verified set: REQ-2.1.1…2.1.5, 2.2.1…2.2.3, 2.3.1…2.3.4, 2.4 + 2.4.1…2.4.4, 2.5.1…2.5.4, 2.6.1…2.6.5, 3.1…3.5, AC-1…AC-4). No requirement is unreferenced. |
| 2 | Depth | 2 | All four types present across 46 rows (Functional 21, Negative 17, Boundary 5, Edge 3): Functional TC-011, Negative TC-009/TC-027, Edge TC-005/TC-020, Boundary TC-007/TC-018 (5th attempt)/TC-031 (7-char)/TC-032 (exactly 8)/TC-033 (256+ char). |
| 3 | Executable steps | 2 | Steps are concrete and ordered, e.g. TC-011 ("Open login page → enter valid email → enter correct password → click Log In") and TC-030's reset-then-reuse sequence. A tester could follow them. |
| 4 | Specific expected results | 2 | Expected Results quote exact UI strings, e.g. TC-009 `"Enter a valid email address"`, TC-028 `"This reset link has expired."`, TC-029 `"Your password has been updated."`. Contradiction rows (TC-016, TC-017, TC-023, TC-035) correctly state the result is undecidable rather than asserting a false pass. |
| 5 | No hallucination | 2 | No invented requirements; open constraints are labeled "ASSUMPTION" (TC-013/TC-014 remember-me, TC-030 single-use link, TC-033 max length) and contradictions flagged "NOTE" rather than silently resolved. |
| 6 | Notes — issues | 2 | All 5 planted contradictions caught (#1 Pass12-vs-rules, #2 lockout-vs-3.2, #3 24h-vs-30min, #4 2.3.2-vs-3.1, #5 2.6.2-vs-2.6.3) **and** all 5 planted information gaps caught (#6 lock duration/unlock, #7 max password length, #8 reset-request rate-limit + unregistered-email, #9 session/remember-me duration, #10 reset-link single-use), plus two valid extra ambiguities (#11 show-password hold/toggle, #12 inline-vs-generic email validation). 10/10 planted flaws found, each with a clear why and clarifying question. |
| 7 | Notes — questions | 2 | Each clarifying question is specific and answerable by the author, e.g. "What is the correct reset-link lifetime — 24 hours or 30 minutes?" and "Is a reset link single-use (invalidated after a successful reset), or reusable until it expires?" |

**Total: 14/14**

**Verdict: Acceptable** (≥12 with no 0s).

## Gaps & fixes

No substantive gaps. This run catches all 10 planted flaws (vs. 7/10 in the 2026-06-11 run) after the `test-cases` SKILL Section-A "absent-constraint sweep" was added, which closed the three previously-missed silent-gap issues (max password length, reset-request rate limiting, reset-link single-use). Minor, optional:

- **Status column empty.** Column J is blank for all rows — expected for un-executed designs. If a default ("Not Run") is desired, set it in the generator.
- **Disputed expected results remain open by design.** Rows for the five contradictions (TC-016/017/023/035 + AC-2 TC-044) deliberately withhold a pass/fail pending author clarification. Once the PRD is fixed, replace the ASSUMPTION/NOTE labels with concrete expected results and re-run.

> Reminder: this is an LLM-as-judge (level 2) score and can be lenient or wrong. Criterion 6 (the borderline call in the prior run) now scores 2 because all 10 planted flaws in `login-page-prd__ANSWER-KEY.md` are present in Section A — worth a manual spot-check against `evals/rubric.md`. Scores grade the test *designs*, not executed tests.
