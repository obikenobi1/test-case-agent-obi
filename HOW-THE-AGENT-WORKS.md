# How the Agent Works (beginner guide)

This explains, in plain language, how this test-case agent is put together — and what each
AI concept (skills, guardrails, evaluation) means here. No prior AI knowledge needed.

---

## 1. The big picture

There is **no program and no server**. The "agent" is just **Claude + a set of
instructions + some helper tools + your folders**:

```
        input/prd1.pdf
              │
              ▼
   ┌─────────────────────┐
   │  Claude reads the    │   ← follows .claude/skills/test-cases/SKILL.md
   │  SKILL.md and does   │   ← uses helper skills: pdf, docx, xlsx
   │  what it says        │
   └─────────────────────┘
              │
     ┌────────┴─────────┐
     ▼                  ▼
 output/prd1/        output/prd1/
 ...testcases.xlsx   ...notes.docx
```

So an "agent" here = **Claude (the brain)** + **a Skill (the instructions)** +
**tools (helper skills)** + **your files (input/output/templates)**. That's it.

---

## 2. The pipeline (what happens on each run)

1. You drop a PRD in `input/` and ask Claude to "generate test cases for input/<file>".
2. Claude **reads** the PRD (PDF, Word, or text).
3. Claude **writes the test-case table first** as Excel → `output/<prd>/...testcases.xlsx`.
4. Claude **writes the notes** as Word → `output/<prd>/...notes.docx`.
5. You **review** the table (you're the human-in-the-loop) and act on the notes.

---

## 3. Skills — what they are

A **Skill** is a folder with a `SKILL.md` file: plain-English instructions that tell Claude
how to do a specific job, plus a short `description` that tells Claude *when* to use it.
When your request matches that description, Claude automatically follows the instructions.

- **Our agent is a skill:** `.claude/skills/test-cases/SKILL.md`.
- **It reuses other skills.** Reading a PDF, reading/writing Word, and writing Excel are
  jobs that built-in skills (`pdf`, `docx`, `xlsx`) already do well. Our skill just *calls*
  them. This is called **composition** — small skills combined into a bigger workflow. You
  don't reinvent PDF reading; you reuse it.

Why a skill instead of code? It's readable, you can edit it in plain English, there's
nothing to install or run, and it's safe (no secrets, no servers).

---

## 4. Guardrails — keeping the agent honest

**Guardrails** are rules that stop the agent from doing the wrong thing. They live in the
"Guardrails" section of the SKILL.md. Ours are:

- **Ground everything in the PRD** — never invent requirements. Label assumptions.
- **Don't fabricate when input is missing** — stop and ask instead of guessing.
- **These are test *designs*, not executed tests** — never claim a test passed/failed.
- **Stay in scope** — QA test design and PRD review only.
- **Surface uncertainty** — write doubts into the notes instead of hiding them.

Guardrails matter because an AI will happily "fill in the blanks" if you let it. For test
cases, a confident-but-made-up requirement is worse than a flagged question.

---

## 5. Evaluation — is the output actually good?

**Evaluation** = checking output quality, not just that it ran. There are three levels;
adopt them in order as your needs grow.

1. **Manual rubric (start here).** You open the output and score it by hand against
   `evals/rubric.md` (coverage, edge cases, no hallucination, etc.). You are the judge.
   Zero setup; perfect while you only have a few PRDs.

2. **LLM-as-judge (this now exists — still no code).** A *second* skill,
   `eval-test-cases`, does exactly this: it reads the PRD + the generated table and notes,
   scores them against the rubric, and lists what's missing. Now Claude grades Claude —
   repeatable and fast, and still just a markdown file. **How to run it:** say "evaluate the
   test cases for `<prd>`"; it writes a report to `output/<prd>/<prd>__eval__YYYY-MM-DD.md`.
   Catch: the judge can be lenient or wrong, so spot-check borderline scores against
   `evals/rubric.md` and your `evals/golden/` examples.

3. **Programmatic eval harness (later — needs code).** A script that loops over many test
   PRDs, runs the agent on each, compares the output to known-good "golden" answers, and
   prints numbers (e.g. "92% requirement coverage", "0 hallucinated requirements"). You run
   it after every change to the SKILL.md to measure — across many PRDs at once, with no
   human reading — whether your edit helped or hurt. That automation is exactly why it needs
   code (the Claude Agent SDK), which is why it's not part of this no-code version yet.

**Recommendation:** levels 1 and 2 are both available now — score by hand when you only have
a run or two, and reach for the `eval-test-cases` skill (level 2) when manual scoring gets
tedious or you want a fast second opinion. Only build level 3 if you start changing the
SKILL.md often and need to catch regressions across many PRDs at once.

---

## 6. What else is in the folder (and why)

Beyond skills, guardrails, and evals, a few things make this reliable:

- **Templates** (`templates/`) — a fixed test-case column schema and notes structure, so
  every run looks the same and can be checked consistently.
- **Golden examples** (`evals/golden/`) — a sample PRD with hand-verified ideal output.
  These double as your eval baseline *and* as examples that improve quality.
- **Human-in-the-loop review** — you check the table before trusting it; the `Status` column
  exists for exactly this. The agent produces a *draft*, not a final answer.
- **Traceability** — the `PRD Reference` column proves each requirement has a test.
- **Run naming/versioning** — timestamped output filenames, one folder per PRD, so history
  is preserved and nothing is overwritten.
- **This guide + the README** — so future-you (or a teammate) can run it cold.

---

## 7. How to improve the agent over time

1. Run it on a PRD. 2. Score the output with `evals/rubric.md`. 3. If something's weak, edit
the plain-English instructions in `.claude/skills/test-cases/SKILL.md` (or a template).
4. Re-run the same PRD and compare (the dated filenames keep both runs). 5. Save your best
run into `evals/golden/` as the new baseline. Repeat. That loop — run, score, tweak the
instructions, re-run — is the core of working with AI.
