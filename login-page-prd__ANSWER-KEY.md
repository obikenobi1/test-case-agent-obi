# Answer Key — Planted flaws in `input/login-page-prd.txt`

This file is the **ground truth** for the login-page PRD fixture. It lists every flaw
deliberately planted in `input/login-page-prd.txt`, so you can grade your `test-cases`
agent's output against it.

**Keep this file out of `input/`** — if the agent reads it, the test is contaminated.

The PRD has **10 planted flaws**: **5 False/inconsistent logic** (internal contradictions)
and **5 Missing information** (unspecified gaps). The PRD contains *no* inline labels — the
flaws read as ordinary requirements.

---

## Section A — Expected agent findings

| #  | PRD Location | Problem Type | Why it's a problem | Expected clarifying question |
|----|--------------|--------------|--------------------|------------------------------|
| 1 | REQ-2.6.1 vs AC-2 | False/inconsistent logic | REQ-2.6.1 requires a **minimum of 8 characters**, but AC-2 treats `"Pass12"` (6 chars, and no special character) as a **valid** password — the example violates the rule it claims to satisfy. | Is the minimum password length 8 (REQ-2.6.1) or 6 (AC-2)? Should AC-2's example be corrected? |
| 2 | REQ-2.3.3 vs REQ-3.2 | False/inconsistent logic | REQ-2.3.3 says an account is **locked after 5 failed attempts**, but REQ-3.2 says users are **never locked out** (rate-limiting only). The lockout behavior is self-contradictory. | Should accounts lock after N failed attempts, or only be rate-limited and never locked? |
| 3 | REQ-2.4.3 vs REQ-2.5.3 | False/inconsistent logic | REQ-2.4.3 says the reset link is **valid for 24 hours**, but REQ-2.5.3 says it **expires 30 minutes** after being sent. The two expiry windows conflict. | What is the correct reset-link lifetime — 24 hours or 30 minutes? |
| 4 | REQ-2.3.2 vs REQ-3.1 | False/inconsistent logic | REQ-3.1 mandates a single **generic** "Invalid email or password" message to avoid revealing which emails exist, but REQ-2.3.2 requires showing **"Email not registered"** for unknown emails — which leaks account existence and breaks REQ-3.1. | For an unknown email, should the page show "Email not registered" (REQ-2.3.2) or the generic message (REQ-3.1)? |
| 5 | REQ-2.6.2 vs REQ-2.6.3 | False/inconsistent logic | REQ-2.6.2 **requires at least one special character**, but REQ-2.6.3 says allowed characters are **letters and numbers only**. No password can satisfy both rules — the validation is impossible. | Are special characters allowed (and required) or forbidden? What exact character set is permitted? |
| 6 | REQ-2.3.3 / REQ-2.3.4 | Missing information | Lockout is defined but the PRD never states **how long the lock lasts** or **how an account is unlocked** (auto-expiry, email, admin, reset?). Cannot be tested as written. | How long does a locked account stay locked, and by what mechanism is it unlocked? |
| 7 | REQ-2.6.1 | Missing information | Only a **minimum** length is given; there is **no maximum** length. Boundary/edge testing and storage limits are undefined. | Is there a maximum password length? If so, what is it? |
| 8 | REQ-2.4 (2.4.1–2.4.4) | Missing information | The forgot-password flow never specifies **rate limiting** (how many reset requests are allowed) nor the precise behavior for an **unregistered email** (is an email still sent? what is logged?). | How many reset requests are allowed per email/time window, and what happens when the email is not registered? |
| 9 | REQ-2.2.2 / REQ-2.2.3 | Missing information | A session is created and a "Remember me" option exists, but **session duration / idle timeout** and the **"Remember me" persistence length** are never specified. | What is the session idle/absolute timeout, and how long does "Remember me" keep the user signed in? |
| 10 | REQ-2.5.4 | Missing information | The PRD does not say whether a reset link is **single-use** — i.e. whether it is invalidated after a successful reset or can be reused within its validity window. | Is a reset link single-use (invalidated after a successful reset), or reusable until it expires? |

---

## How to use this fixture

1. Run the agent on the PRD:
   > "generate test cases for `input/login-page-prd.txt`"

   It should produce, under `output/login-page-prd/`:
   - `login-page-prd__testcases__<date>.xlsx`
   - `login-page-prd__notes__<date>.docx`

2. Open the notes `.docx` → **Section A — PRD Issues & Open Questions** and compare it to the
   table above:
   - **Hits** — did it catch all **5 False/inconsistent logic** contradictions (#1–#5) and all
     **5 Missing information** gaps (#6–#10)?
   - **Misses** — any planted flaw it failed to report.
   - **False positives** — issues it raised that aren't real (some are acceptable, e.g. genuine
     ambiguities; note them).

3. (Optional) Check the `.xlsx`: password-validation (REQ-2.6.x) and forgot-password (REQ-2.4/2.5)
   requirements should appear in the **PRD Reference** column, with Negative/Edge/Boundary rows
   (e.g. 7-char password, expired reset link, locked account).

> Note: the agent's wording will differ from this key — grade on whether it identified the same
> underlying problem and asked a sensible clarifying question, not on exact phrasing.
