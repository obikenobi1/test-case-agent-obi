# Golden baselines

Frozen snapshots of **known-good runs** to compare future `test-cases` SKILL / template
changes against. When a change lands, re-run the same PRD and diff its fresh output against the
matching folder here — coverage, depth, and the Section-A issue list should not regress.

Each subfolder is one promoted run, mirroring `output/<prd-name>/`:

- the **PRD** that produced it (the exact input),
- the winning **`__testcases__<date>.xlsx`** and **`__notes__<date>.docx`**,
- the **`__eval__<date>.md`** scorecard recording *why* it was promoted.

Dated filenames are kept as-is so each baseline's provenance is clear.

> The answer key (`login-page-prd__ANSWER-KEY.md`) is intentionally **not** copied here — it
> stays at the repo root, away from `input/`, so it can never contaminate a generation run.

## Current baselines

| PRD | Promoted run | Score |
|-----|--------------|-------|
| `login-page-prd` | `2026-06-14` | 14/14 — all 10 planted flaws caught |
