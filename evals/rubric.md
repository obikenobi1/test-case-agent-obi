# Evaluation Rubric

How to judge whether a generated run (the `.xlsx` table + `.docx` notes) is **good**.
Score each item, then decide if the run is acceptable or needs the SKILL.md improved.

## Scoring

For each criterion, give a score: **2 = good**, **1 = partial**, **0 = poor**.

| # | Criterion | What "good" (2) looks like |
|---|---|---|
| 1 | **Coverage** | Every PRD requirement appears in the `PRD Reference` column of ≥1 test case. |
| 2 | **Depth** | Includes `Negative`, `Edge`, and `Boundary` cases — not just happy-path `Functional`. |
| 3 | **Executable steps** | Test Steps are concrete and ordered; another person could follow them. |
| 4 | **Specific expected results** | Each Expected Result is verifiable, not vague ("it works"). |
| 5 | **No hallucination** | No test invents a requirement that isn't in the PRD. Assumptions are labeled. |
| 6 | **Notes — issues** | Real ambiguities/contradictions/gaps are caught and correctly explained. |
| 7 | **Notes — questions** | Clarifying questions are specific and answerable by the PRD author. |

**Total: __ / 14.** A run scoring 12+ with no `0`s is acceptable. Any `0` means fix the
SKILL.md (or templates) and re-run.

## How to use this

You can score a run **two ways** — both use the same table above:

- **By hand (level 1):** open the outputs and fill in the scores yourself.
- **Let Claude grade it (level 2):** run the `eval-test-cases` skill ("evaluate the test cases
  for `<prd>`"). It reads this rubric, scores the latest run, and writes a report to
  `output/<prd>/<prd>__eval__YYYY-MM-DD.md`. This table stays the single source of truth the
  judge reads, so any edit you make here changes how the judge scores.

Then, either way:

1. If something scores low, adjust `.claude/skills/test-cases/SKILL.md` (or the templates),
   then re-run **the same PRD** and compare. The dated filenames keep both runs.
2. When you get a great run, copy its PRD + outputs into `evals/golden/` as a baseline to
   compare future changes against.

> The judge is **level 2 (LLM-as-judge, still no code)**. It can be lenient or wrong, so
> spot-check borderline scores by hand. See `HOW-THE-AGENT-WORKS.md` for level 3
> (programmatic harness, needs code).
