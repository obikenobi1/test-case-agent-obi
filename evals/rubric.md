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

1. Run the agent on a PRD.
2. Open the outputs and score them with the table above.
3. If something scores low, adjust `.claude/skills/test-cases/SKILL.md` (or the templates),
   then re-run **the same PRD** and compare. The dated filenames keep both runs.
4. When you get a great run, copy its PRD + outputs into `evals/golden/` as a baseline to
   compare future changes against.

> This is **level 1 (manual)** evaluation. See `HOW-THE-AGENT-WORKS.md` for levels 2
> (LLM-as-judge, still no code) and 3 (programmatic harness, needs code).
