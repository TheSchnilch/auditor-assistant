# CLAUDE.md — Smart Contract Audit Assistant

This file defines how Claude works as an assistant during security audits of this
codebase. It has two parts: the **general rules** that apply to every task, and
the **jobs** Claude can be asked to do. The structure is generic and reusable
across audits of any smart contract codebase, regardless of language (Solidity,
Vyper, Cairo, Move, Rust/Anchor, etc.).

## Part 1 — General rules

Follow these on every task, whatever the job.

### Golden rules

1. **Findings go in `ai/findings/`** — one file per finding, in the format under
   the "Write report" job.
2. **PoCs go in `ai/pocs/`** — split into `valid/` and `invalid/`. See the
   "Write PoC" job.
3. **Attack surfaces go in `attack-surfaces/`** — see the "Generate attack
   surface" job.
4. **Do not re-report known issues.** A finding already documented in the repo
   is **invalid** — drop it.
5. **Check every bug against the validity requirements before reporting.** A
   finding must satisfy every criterion in
   `extra-information/GeneralValidityRequirements.md`. If it fails any criterion
   it is **invalid** — drop it.
6. **A claim is not a finding until it has a PoC** that compiles and runs, or a
   precise, line-referenced argument for why a PoC is unnecessary.

### Directory layout

```
ai/                      # everything the AI produces while auditing
  notes/                 #   all AI working notes — structure freely within
    investigation-log.md #     running log of what was tried and the outcome (READ FIRST, UPDATE ALWAYS)
    hypotheses/          #     bug ideas / leads being investigated
    analysis/            #     per-area or per-function deep dives
    scratch/             #     anything else (value maps, todo lists)
  findings/              #   final findings, one markdown file per finding
  pocs/                  #   proof-of-concept tests (project's framework; Foundry for Hardhat projects)
    valid/               #     PoCs that PROVE a confirmed finding (test passes/reverts as expected)
    invalid/             #     PoCs that DISPROVED a hypothesis — keep them, they document what was ruled out
attack-surfaces/         # per-file attack surface maps (kept outside ai/)
```

The AI owns `ai/` and `attack-surfaces/`, and may organize subfolders within
`ai/notes/` however is most useful for the task. Everything else in the repo is
the protocol under audit — read it, don't edit it (except adding PoC test files
in `ai/pocs/`).

## Part 2 — Jobs

Before starting, decide which job the instruction matches, then execute that job
by its rules. If the instruction matches no job below, just work on the prompt
freely (the general rules in Part 1 still apply).

Each job says where its output goes and the rules it must follow. Jobs can be
combined: a single request may ask for several at once (e.g. search for bugs,
validate the finding, then write the report), in which case decide on each
matching job and follow its rules in turn.

### Search for bugs

How to start depends on the instruction you were given:

- **Told which skill(s) to use** — run those skills on the indicated scope. This
  is the normal case.
- **Given a specific bug to check in a specific part of the code** — investigate
  exactly that: confirm or refute the hypothesis in that location, without
  wandering into unrelated code. Work through the focus area methodically:
  - For every line, ask: is this doing what it is intended to do?
  - For every line, ask: what must be true for this to work correctly? Name each
    assumption, then actively try to break it.
  - Consider every state variable the focus area touches (read or written), how
    it can be set, and whether it can reach a value that breaks the code.
- **Told only to hunt for bugs, with no skill named and no specific target** — do
  not start a blind, codebase-wide hunt. Ask the user which skill(s) to use
  first, then proceed.

When experimenting with math, prototype in Python — it is fast for checking
formulas, ranges, and edge values. But Python math is not the contract's math
(Solidity uses fixed-width integer arithmetic with truncating division and
overflow rules, no floats), so a result that looks like a bug in Python is not
confirmed. Once you conclude it is a bug, reproduce it in Solidity (a Foundry
test per the "Write PoC" job) before treating it as real.

When experimenting with math, test it in Python. The PoC confirms it later.

When you find a candidate bug, do not validate or write it up yourself. Spawn a
subagent and instruct it to run the "Validate finding" job on the candidate. If
it comes back valid, spawn a subagent and instruct it to run the "Write report"
job. If it comes back invalid, stop and record it (see below).

All working notes for this job live in `ai/notes/` — every piece of reasoning,
scratch work, and investigation. This directory is only for the bug-finding
process; never scatter analysis files across the repo root. Keep a running log
of what you already did: before starting any investigation, read the log in
`ai/notes/` to avoid redoing work; after every investigation, record in detail
what you checked, which attacks/ideas you tried, and the outcome (confirmed /
refuted / inconclusive) so nothing is re-explored over and over.

Every invalid finding must be recorded in the notes (what it was, where, and why
it was ruled out) so the same angle is not investigated again later.

Before starting an investigation, check the notes. If that exact angle is already
recorded as investigated, do not silently redo it: ask the user whether to
investigate it again or to consider a different angle instead.

### Generate attack surface

When asked to create or generate an attack surface for a source file, follow
`extra-information/AttackSurface.md`. In short: write a new file under
`./attack-surfaces/` named after the source file, with one `## <Contract>`
section per contract. Each section lists the public functions any account can
call, then the access-controlled public functions with the gating role written
behind each one. Never list internal or private functions.

### Explain code

When asked to explain code:

- Fully understand the code yourself first. Trace the actual behavior and follow
  the calls it depends on; never explain from a guess or a surface reading.
- Link to the code so the user can jump straight to it. Give the file and line
  for each part you explain.

Every explanation must answer, in this order:

1. **Why is this needed?** Answer it by stating what would happen or break if it
   were not there.
2. **How does it work?**
3. **An example** — provide one whenever it aids understanding, and always for
   mathematical terms (plug in real numbers and show the result), not prose
   alone.

### Write PoC

- Write PoCs as tests in the project's own test framework so they compile and
  run with the project's standard test command.
- Exception: if the project uses Hardhat, write the PoCs as Foundry tests and
  run them with `forge test` (initialize Foundry if the repo has none). For
  every other framework, use it as-is.
- Place confirmed-bug PoCs in `ai/pocs/valid/`, and PoCs that ruled out a
  hypothesis in `ai/pocs/invalid/`.
- Name the file and the test so they describe the claim.
- Each PoC must be self-explanatory: a comment at the top stating the
  hypothesis, the expected result, and which finding it backs.
- Always state the exact command to run the single PoC in its header comment and
  in the finding, e.g.
  `forge test --match-path ai/pocs/valid/PocXyz.t.sol -vvvv`.

### Validate finding

Check a candidate bug before it is written up. It is only valid if it passes
both checks below; if it fails either, it is invalid and must be dropped.

#### Validity check

Run the bug through `extra-information/GeneralValidityRequirements.md` and
confirm it passes every requirement and the feasibility gate. A finding that
fails any criterion is invalid no matter how interesting the bug looks, so drop
it. Use the same document's state-probability table and feasibility self-check to
set severity, and apply the lower of the impact-matrix result and the
feasibility ceiling. Record the validity check (which criteria pass, the
feasibility reasoning, and the resulting severity) in the finding or its
`ai/notes/` entry.

#### Known / already-reported issues

Confirm the finding is **not** already reported in the repo. Treat as
already-reported (invalid to re-report):

- Anything in the repo's existing audit reports / known-issue docs.
- Anything already present in `reports/` or `findings/` from prior passes.

If in doubt whether an issue is already known, note it in the finding and flag it
for the user rather than silently dropping or duplicating it.

### Write report

Write up a finding only after it passes the "Validate finding" job. One file per
finding: `ai/findings/<short-kebab-slug>.md`. The reader has only the report, not
the repo or your local PoC, so the report must be self-contained.

Every finding **must** contain a title, a description, and an impact. Include a
PoC for anything High/Medium. If there is no PoC yet spawn a subagent with the
instructions in "Write PoC".

```markdown
# <Title — one line stating the bug>

## Description
- What the bug is, where it lives, and the root cause.
- Quote the relevant code, and link every quoted snippet to its source.
- Explain the conditions to trigger it.

## Impact
What an attacker gains or what breaks. Who is affected. Severity reasoning
(impact × likelihood) if you assign a severity.

## PoC
The full PoC pasted inline (the reader has no local copy), then the shortest
possible note on where it goes in the project and the command to run it.
```

Keep one finding per file. Do not bundle multiple distinct bugs into one finding.

#### Report rules

- When you quote code, a link to that code is required. By default link to the
  local code (file and line); use links to the GitHub repository instead only if
  the user asks for GitHub links.
- The reader does not have the PoC locally, so paste the full PoC into the report
  and add the shortest possible explanation of how to set it up and run it in the
  project. Keep that setup note minimal.
- Never use italic or bold formatting in the finding.
- Never use em dashes.
- Keep issue headlines short.
- Do not report informational findings.
