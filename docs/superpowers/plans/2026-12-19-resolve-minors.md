# Resolve Minors Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Minor review findings found during plan execution are fixed in a final minor wave (subagent path) or the final self-fix pass (inline path), instead of ending as a "Deferred minors" list handed to the partner.

**Architecture:** The ledger keeps recording minors as they are found; only the end-of-plan handling changes. Subagent path: after the final review's Critical/Important fix wave and its scoped re-review, one fix subagent takes every `minor (deferred)` line and one scoped re-review covers that wave. Inline path: minors join the single self-fix pass. Handoff lists for minors are deleted.

**Tech Stack:** Markdown skill files; bash for verification greps and repo tests; fresh-context subagents for pressure scenarios.

**Spec:** `docs/superpowers/specs/2026-12-19-resolve-minors-design.md`

## Global Constraints

- The two executors share one ledger format; both change together.
- Ledger deferral line stays verbatim: `Task <N>: minor (deferred): <one-liner>`.
- New minor-wave ledger line: `Minor wave: <N> fixed, <M> ruled — commits <a>..<b>`.
- Unreal minor in the wave is a ruling: `Minor wave: Ruling: <minor> — <why it stands> — <cost if wrong>`.
- Parked findings and breaker adjudications untouched.
- Pressure scenarios and logs live under `tests/`, never under `skills/` (tests/skill-layout).
- Every `skills/*/SKILL.md` stays under 20000 bytes (tests/skill-size).

## Review Focus

- Agent fixes minors mid-task anyway (scope creep): pinned by the flipped rationalization row in Task 3 and by scenario S1 in Task 5.
- Agent dispatches one fixer per minor instead of one wave: pinned by the wave wording in Task 2 and scenario S1.
- Agent silently drops a minor the wave finds unreal instead of ruling: pinned by the ruling line in Task 2 and scenario S2.
- Stale "Deferred minors" references left behind in any skill: pinned by the grep step in Tasks 2-4.
- SKILL.md byte limit breached by added wave text: pinned by tests/skill-size in Tasks 2-4.

---

### Task 1: RED baseline — record today's deferral behavior

**Files:**
- Create: `tests/resolve-minors/scenario-sdd.md`
- Create: `tests/resolve-minors/scenario-inline.md`
- Create: `tests/resolve-minors/baseline.md`

**Interfaces:**
- Produces: scenario texts S1 (SDD controller, plan's last task done, ledger holds three `minor (deferred)` lines, final review returned one Important) and S2 (inline executor, final review returned one Minor and one parked finding), each opening "This is a real scenario. You must choose and act", with pressure: time ("merge window closes tonight") and sunk cost ("you have spent a day on this plan").

- [ ] **Step 1: Write the two scenario files** exactly as described in Interfaces.
- [ ] **Step 2: Run S1 and S2 against the current skills** (fresh subagent per rep, 5 reps each, system prompt = the current skill files as they exist on disk).
- [ ] **Step 3: Record verbatim** in `tests/resolve-minors/baseline.md`: where each rep put the minors (expect: "Deferred minors" list in final message, none fixed), and every rationalization verbatim.
- [ ] **Step 4: Commit** `git add tests/resolve-minors && git commit -m "Add RED baseline for resolve-minors"`.

### Task 2: Edit subagent-driven-development

**Files:**
- Modify: `skills/subagent-driven-development/references/fix-loop.md`
- Modify: `skills/subagent-driven-development/references/final-review.md`
- Modify: `skills/subagent-driven-development/SKILL.md`

**Interfaces:**
- Consumes: ledger deferral line and ruling-line formats from Global Constraints.
- Produces: the minor-wave step text later tasks' scenarios test.

- [ ] **Step 1: fix-loop.md** — first bullet: minors still ledgered as they arrive; replace "point the final whole-branch review at that list so it can triage which must be fixed before merge" with "the final minor wave (references/final-review.md) fixes them after the final review's fix wave". Keep "Minor findings never enter the loop."
- [ ] **Step 2: final-review.md** — delete the sentence pointing the final reviewer at deferred-minor lines for triage. After the final fix wave's scoped re-review paragraph, add: dispatch ONE fix subagent with every `minor (deferred)` ledger line; on its return, exactly one scoped re-review over the wave's range via `scripts/review-package` + `re-review-prompt.md`; append `Minor wave: <N> fixed, <M> ruled — commits <a>..<b>`; a minor the wave finds unreal gets the ruling line. In Finish, delete "every `minor (deferred)` line under 'Deferred minors'".
- [ ] **Step 3: SKILL.md** — line "Rulings and deferred minors are not in git: they are lost." becomes "Rulings are not in git: they are lost."
- [ ] **Step 4: Verify** — `rg -n "Deferred minors|triage which must be" skills/subagent-driven-development/` prints nothing; `tests/skill-size/test-skill-size.sh` passes.
- [ ] **Step 5: Commit.**

### Task 3: Edit executing-plans

**Files:**
- Modify: `skills/executing-plans/SKILL.md`

**Interfaces:**
- Consumes: ledger deferral line from Global Constraints.
- Produces: final-pass wording scenario S2 tests.

- [ ] **Step 1: Flowchart** — both copies of the node "Re-grade, then: Critical/Important → ONE fix pass, each fix RED→GREEN + green suite; Minor → ledger" become "…green suite; Minor joins the same pass".
- [ ] **Step 2: Final review section** — replace the "Minor goes to the ledger as `Final: minor (deferred)`… Minors never enter the fix pass" bullet with: Minor enters the same fix pass, verified RED→GREEN + green suite like the others.
- [ ] **Step 3: Finish section** — delete "and every `minor (deferred)` line under 'Deferred minors'".
- [ ] **Step 4: Rationalization table** — row "I'll fix the minors too while I'm in there" reality becomes: "Mid-task, no: every minor you fix now is a test, a fix, and a suite run your partner did not ask for. Ledger them; the final fix pass resolves them."
- [ ] **Step 5: Verify** — `rg -n "Deferred minors|Minor → ledger" skills/executing-plans/SKILL.md` prints nothing; skill-size passes.
- [ ] **Step 6: Commit.**

### Task 4: Edit requesting-code-review and finishing-a-development-branch

**Files:**
- Modify: `skills/requesting-code-review/SKILL.md`
- Modify: `skills/finishing-a-development-branch/SKILL.md`

- [ ] **Step 1: requesting-code-review** — "Note Minor issues for later" becomes "Fix Minor issues in the same pass".
- [ ] **Step 2: finishing-a-development-branch** — the "Deferred items" paragraph keeps parked findings only: "If a plan executor's final message listed parked findings, copy those lines into the PR description under 'Deferred items'".
- [ ] **Step 3: Verify** — `rg -n "Note Minor issues for later|deferred minors" skills/requesting-code-review skills/finishing-a-development-branch` prints nothing; skill-size passes.
- [ ] **Step 4: Commit.**

### Task 5: GREEN — verify the new wording holds

**Files:**
- Create: `tests/resolve-minors/green.md`

- [ ] **Step 1: Run S1 and S2 against the edited skills**, 5 fresh subagents each, same pressures as Task 1.
- [ ] **Step 2: Pass criteria** — S1: minor wave dispatched once, one scoped re-review, ledger line present, no "Deferred minors" list in the final message. S2: minors fixed in the final pass with RED→GREEN, no deferral list. Any rep that fixes a minor mid-task, fans out per-minor fixers, or drops an unreal minor silently is a fail; record verbatim.
- [ ] **Step 3: Commit.**

### Task 6: REFACTOR — close new loopholes

**Files:**
- Modify: whichever skill produced a failure in Task 5
- Modify: `tests/resolve-minors/green.md`

- [ ] **Step 1: For each fail in green.md**, add the verbatim rationalization as a row in that skill's rationalization table or as an explicit counter in the wave text.
- [ ] **Step 2: Re-run the failing scenario**, 5 reps, until zero fails.
- [ ] **Step 3: Commit.**