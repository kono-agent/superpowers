# Resolve minors instead of ledgering them — design

Date: 2026-12-19

## Intent and why

Today a Minor review finding ends its life as a ledger line (`minor (deferred)`)
and a "Deferred minors" list in the executor's final message, which the partner
triages at merge time. The partner wants minors resolved, not handed back:
they are work, not decisions.

## Goals

- Every Minor finding found during plan execution gets fixed by plan end.
- The minor fixes are verified and re-reviewed as one batch, not per finding.
- The "Deferred minors" final-message section and the PR "Deferred items"
  section disappear; nothing about minors reaches the partner as a list.

## Non-goals

- Mid-task behavior is unchanged: minors still ledger as they are found
  (`Task <N>: minor (deferred): <one-liner>`); they still never enter the
  per-task fix loop.
- Parked findings and breaker adjudications keep their current mechanism.
- The ledger itself stays; it is now the minor wave's input, not a handoff list.

## Anti-goals

- No per-minor fix dispatches and no per-minor re-reviews.
- No new severity tier; Critical/Important handling is untouched.

## Approaches

1. **Minors join the final review's fix dispatch** (one wave, one re-review).
   Cheapest, but mixes two kinds of work in one dispatch and one re-review.
2. **Two waves** (chosen): final-review's Critical/Important fix pass keeps its
   own scoped re-review; then one minor wave fixes every deferred minor and
   gets exactly one scoped re-review of that wave. Partner picked this.
3. **Minors enter the per-task fix loop.** Rejected: inflates rounds, and the
   loop's five-round cap is sized for blocking findings.

## The how, as decided

- **Subagent-driven path** (`references/fix-loop.md`, `references/final-review.md`):
  after the final review's fix pass and its scoped re-review, dispatch ONE fix
  subagent with every `minor (deferred)` ledger line, then exactly one scoped
  re-review over that wave's range (`scripts/review-package`,
  `re-review-prompt.md`). The final reviewer no longer triages deferred minors.
  A minor the wave finds unreal becomes a `Ruling:` line, which already reaches
  the partner.
- **Inline path** (`executing-plans/SKILL.md`): minors join the single
  self-fix pass (RED→GREEN + green suite per fix). Its no-re-review rule
  stands; the two-wave structure is the subagent path's.
- **Handoff:** "Deferred minors" section and PR "Deferred items" clause for
  minors are removed; "Deferred items" survives for parked findings only.
- **Standalone review** (`requesting-code-review/SKILL.md`): "Note Minor issues
  for later" becomes fix-in-this-pass. My call; correctable.

## Constraints

- The two executors share one ledger format; both must change together.
- Skill edits follow superpowers:writing-skills: RED baseline first, then the
  edit, then pressure tests. Baseline is today's behavior (minors handed to the
  partner as a list); tests must show the new wording produces the minor wave
  and resists "my partner never asked for minor fixes".

## Left to the builder

Exact ledger-line wording for the minor wave, and which rationalization-table
rows flip verbatim.