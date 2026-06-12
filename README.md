# test-case-agent-obi

A **test case generation agent** built as a Claude Code **Skill** (no code, no servers).

Give it a PRD (PDF, Word, or text) and it produces two files:

1. **An Excel test-case table** (`.xlsx`) — generated first, for you to review.
2. **A Word notes document** (`.docx`) — PRD logic/ambiguity issues with clarifying
   questions, plus recommendations.

## How to use it

1. Drop your PRD into the **`input/`** folder — e.g. `input/prd1.pdf`.
2. In Claude Code (opened in this folder), say:
   > generate test cases for input/prd1.pdf
3. Find the results in **`output/prd1/`**:
   - `prd1__testcases__YYYY-MM-DD.xlsx`
   - `prd1__notes__YYYY-MM-DD.docx`
4. Review the table, fill the **Status** column, and use the notes to follow up on the PRD.

To process several PRDs over time, just keep adding files to `input/`. Each PRD gets its own
`output/<name>/` folder, and re-runs are timestamped — **nothing is overwritten and you
never have to delete files by hand.**

## Scoring a run (optional)

Want a quality check without scoring by hand? After a run exists, say:
> evaluate the test cases for input/prd1.pdf

Claude reads the PRD and the generated files, scores them against `evals/rubric.md`, and writes
a report to `output/prd1/prd1__eval__YYYY-MM-DD.md` (a per-criterion score, a total `/14`, a
verdict, and a list of gaps to fix). An LLM judge can be lenient or wrong, so spot-check
borderline scores yourself. See `HOW-THE-AGENT-WORKS.md` for the bigger picture (this is
"level 2" evaluation).

## What's in this folder

| Path | What it is |
|---|---|
| `.claude/skills/test-cases/SKILL.md` | **The agent** — the instructions Claude follows. |
| `.claude/skills/eval-test-cases/SKILL.md` | **The judge** — scores a generated run against the rubric. |
| `input/` | Your permanent PRD library (gitignored — kept off git). |
| `output/<prd>/` | Generated results, one folder per PRD (gitignored). |
| `templates/` | The test-case column schema and the notes-document structure. |
| `evals/rubric.md` | Checklist for judging if output is good. |
| `evals/golden/` | Sample PRD + hand-checked ideal output (your quality baseline). |
| `HOW-THE-AGENT-WORKS.md` | Beginner-friendly explanation of how all this works. |

New to this? Read **[HOW-THE-AGENT-WORKS.md](HOW-THE-AGENT-WORKS.md)** first.

## Git

Only the **framework** is committed (Skill, templates, rubric, docs, golden samples). Your
real PRDs and generated outputs are excluded by `.gitignore`. There are no API keys or
secrets anywhere, so it's safe to push:

```
git init
git add .
git status        # confirm no real PRDs/outputs are staged
git commit -m "Initial commit: test case agent"
git push
```
