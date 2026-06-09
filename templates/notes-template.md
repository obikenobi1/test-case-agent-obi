# Notes Document Template

The generated notes `.docx` must follow this structure.

---

## Title

`Test Case Notes — <PRD name>`

**PRD source:** `<input file name>`
**Date:** `YYYY-MM-DD`

---

## Section A — PRD Issues & Open Questions

For **each** problem found in the PRD, add a row to this table. Problem types:
*Ambiguity*, *Contradiction*, *Missing information*, *False/inconsistent logic*.

| # | PRD Location | Problem Type | Why it's a problem | Clarifying Question |
|---|---|---|---|---|
| 1 | *(quote or section ref)* | *(type)* | *(explanation)* | *(specific question for the author)* |

> If **no** issues were found, write one sentence saying so explicitly — e.g.
> "No logical issues, contradictions, or ambiguities were found in this PRD."
> Do **not** leave the section empty and do **not** invent issues.

---

## Section B — Recommendations

A short bulleted list of practical suggestions, for example:

- Improvements to make the PRD clearer or more testable.
- Areas that likely need more requirements before testing.
- Suggested priorities or risks to watch.

---

*These notes describe test **designs** and PRD review observations. They do not represent
executed tests, and no test has been marked pass/fail.*
