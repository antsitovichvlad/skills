---
name: plan-review-loop
description: >-
  Writes an implementation plan and runs it through a chain of fresh reviewer
  subagents, revising after each round, until independent reviewers find nothing
  that blocks execution. Use when the user asks to plan a feature, refactor, or
  migration and wants the plan reviewed or "100% ready" before any code is
  written, or asks to review, harden, or stress-test an existing plan with agents.
---

# Plan Review Loop

Produce a plan that an executor can follow from top to bottom without asking a single
question. Get there by a chain of reviewer subagents: each round a **new** reviewer reads the
current plan cold, reports defects, the planner fixes them, and the next reviewer starts over.

**Core rule:** the plan is ready only when two reviewers in a row, each with no memory of earlier
rounds, find zero blocking issues. One clean review is not enough — a single reviewer can be lax.

**Never write code in this skill.** The output is a plan. Execution is a separate step the user
starts.

---

## Workflow

```
- [ ] Step 1: Pin down the goal
- [ ] Step 2: Research the code and draft the plan
- [ ] Step 3: Review round (fresh subagent)
- [ ] Step 4: Triage findings and revise
- [ ] Step 5: Repeat 3–4 until the exit condition holds
- [ ] Step 6: Hand the plan to the user
```

### Step 1: Pin down the goal

Restate the task in one or two sentences, plus the done criteria. If something only the user
can decide is unclear (product behavior, scope, a trade-off with no default), ask now — reviewers
cannot answer it and the loop will stall on it later. Do not ask about anything you can read in
the code.

### Step 2: Research and draft

Read the code the change touches before writing a single step: entry points, callers, tests,
config, migrations, public exports. Every file, function, and command in the plan must be
verified to exist (or be marked as new).

Write the plan to a file so every reviewer reads the same text. Default path: `PLAN.md` in the
repo root, unless the user names another location. Do not commit it.

Use this structure:

```markdown
# Plan: <title>

## Goal
<1–2 sentences>

## Done when
- <observable, checkable criterion>

## Out of scope
- <what this plan deliberately does not do>

## Context
<facts from the code the executor needs: file:line references, existing patterns to follow>

## Steps
### 1. <imperative title>
- Files: `path/to/file.ts` (`functionName`)
- Change: <exact change, specific enough to do without guessing>
- Depends on: <step numbers or "none">
- Verify: <command or test that proves this step worked>

## Risks and rollback
- <risk> → <mitigation / how to undo>

## Open questions
<must be empty when the plan is ready>

## Review log
| Round | Reviewer focus | Blockers | Majors | Result |
| --- | --- | --- | --- | --- |
```

### Step 3: Review round

Spawn a **new** subagent for every round. Never reuse a reviewer from an earlier round — a
reviewer that saw the previous version is anchored on it and misses what changed.

- Claude Code: `Agent` tool (`general-purpose`), run in the foreground.
- Cursor / Codex / others: the platform's subagent or task tool.
- No subagent tool available: tell the user the loop cannot run here and stop. Do not fake a
  review by re-reading the plan yourself.

Rotate the focus so each round looks from a different angle:

| Round | Focus |
| --- | --- |
| 1 | **Correctness and completeness** — does the plan solve the goal? Missed callers, tests, config, data? |
| 2 | **Executability** — dry-run the plan as the executor. Where would you have to stop and ask or guess? |
| 3 | **Risk** — edge cases, data loss, security, backwards compatibility, order of steps, rollback |
| 4+ | **Full review** — all of the above |

Reviewer prompt (fill in the brackets, pass the plan path, not your opinion of it):

```text
You are reviewing an implementation plan before anyone writes code. You have no
context except this message and the repository at <repo path>.

Plan: <absolute path to PLAN.md>
Focus this round: <focus from the table>

Read the plan, then verify it against the actual code. Open every file and symbol
it names. Do not trust the plan's claims about the code.

Do not rewrite the plan and do not edit any files. Report defects only.

Already rejected in earlier rounds (do not re-raise unless you have new evidence):
<list of rejected findings with the reason, or "none">

Report in exactly this format:

VERDICT: READY | NOT READY

FINDINGS:
- [BLOCKER|MAJOR|MINOR] <step or section> — <defect>
  Evidence: <file:line, command output, or quote from the plan>
  Fix: <concrete change to the plan>

Severity:
- BLOCKER: executing the plan as written fails, breaks something, or needs a
  question answered first.
- MAJOR: the plan works but misses a caller, test, edge case, or verification
  that a careful engineer would add.
- MINOR: wording, ordering, or clarity that does not change the result.

READY means zero BLOCKER and zero MAJOR findings.
If you find nothing, say so — do not invent findings to look thorough.
```

### Step 4: Triage and revise

For every finding, decide and record:

| Decision | When |
| --- | --- |
| **Accept** | Evidence checks out in the code. Revise the plan. |
| **Reject** | Contradicted by the code or out of scope. Write a one-line reason; it goes to the next reviewer's "already rejected" list. |
| **Ask user** | Needs a decision only the user can make. Add to **Open questions** and ask the user before the next round. |

Verify a finding's evidence yourself before accepting it — reviewers can be wrong too. Fix
every accepted BLOCKER and MAJOR. Fix MINORs when cheap. Add a row to the **Review log**.

When revising, change only what the findings require. A rewrite of an untouched section gives
the next reviewer new surface to find problems in and the loop never converges.

### Step 5: Exit condition

Stop the loop when **all** hold:

1. Two consecutive rounds return `READY` with zero BLOCKER and zero MAJOR findings.
2. **Open questions** is empty.
3. The readiness checklist below passes.

A round that returns `READY` after you changed the plan in the same round does not count — the
counter resets whenever the plan changes because of a BLOCKER or MAJOR.

**Cap: 6 rounds.** If the plan is still not ready after 6, stop and report to the user: what
keeps coming back, which findings you rejected and why, and what decision would unblock it. A
plan that will not converge usually means the goal is unclear or too big — suggest splitting it.

### Step 6: Hand off

Give the user:

- The path to the final plan.
- The review log table (rounds, findings per round, result).
- Rejected findings worth knowing about, with the reason.
- One line on how to start execution (for example "execute PLAN.md step by step").

Do not start executing unless the user asks.

---

## Readiness checklist

The plan is not ready while any of these fails:

- [ ] Goal and **Done when** are concrete and checkable.
- [ ] Every file, function, and command named in the plan exists in the repo (or is marked new).
- [ ] Every step says exactly what changes — no "update as needed", "handle edge cases", "TBD".
- [ ] Every step has a **Verify** line with a runnable command or a specific test.
- [ ] Step order respects dependencies; no step uses something a later step creates.
- [ ] All callers, tests, fixtures, config, and exports the change touches are covered.
- [ ] Destructive or irreversible steps (migrations, deletes, data changes) have a rollback.
- [ ] **Out of scope** is written down.
- [ ] **Open questions** is empty.

## Anti-patterns

| Don't | Why |
| --- | --- |
| Reuse the same reviewer across rounds | It is anchored on the previous version and confirms its own earlier advice. |
| Tell the reviewer what you think is wrong | You get your hypothesis back, confirmed. Pass the plan, not your conclusion. |
| Accept every finding without checking | Reviewers hallucinate too. Unverified fixes add new defects. |
| Stop after the first `READY` | One lax reviewer is not proof. Two independent clean rounds are. |
| Loop forever on MINOR findings | MINORs never block exit. |
| Let reviewers answer product questions | Guesses become requirements. Ask the user. |
| Start coding "while the review runs" | The plan may still change. Code waits for the final plan. |
