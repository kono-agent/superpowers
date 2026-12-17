---
name: design-principles
description: "Use when designing or implementing work. Engineering principles: experience-first targets, first-principles redesign, domain modeling, reader load, boundary discipline, type discipline, idempotent operations, and levers over hand work."
---

# Design Principles

## Experience First

When implementation convenience conflicts with user delight, choose delight.

- Every feature, control, and option must be justified
- Ship less, ship better (polished experience with three features beats
  rough one with ten)
- Prototype before committing (design decisions are cheaper in throwaway
  HTML than production code)
- Get the details right (transitions, alignment, spacing, feedback, error
  states)
- Tighten the core loop (every feature should serve the central workflow or
  get out of the way)

The user is whoever consumes the work. For a UI that is the end user. For a
library or an internal API it is the colleague who imports it. The engineer
who maintains the code next is a user too. Weigh their experience the same
way, and explain impact from their perspective.

Foundations should serve the experience. Foundational thinking governs the
*sequence* of work. This principle governs the *target*.

## Redesign From First Principles

When integrating a change, don't bolt it onto the existing design. Redesign
as if the requirement had been a foundational assumption from the start.

- Read all affected files and understand the current design
- Ask: "if we were writing this from scratch with this new requirement,
  what would we build?"
- Propagate the change through every reference: types, docs, examples,
  rationale sections
- Think about the whole redesign, then deliver it incrementally

This is the method for preserving option value when integrating changes into
an existing design.

## Model the Domain

Encode the domain in a data structure instead of scattering it across
conditionals. The right structure makes invalid states unrepresentable and
deletes branches.

Reach for a state machine instead of scattered booleans or phase checks, a
typed model instead of loose parameters, a map, registry, or discriminated
union instead of branching spread across files, a reducer instead of ad hoc
mutations, and an index, queue, or normalized collection where the access
pattern calls for it.

Do not force it. Keep boring code when the shape is clear, local, and
unlikely to grow, and distrust an abstraction that adds indirection without
removing branches or invalid states.

The sign that you skipped this: a feature that grows an if/else chain by one
more branch, or a second boolean that must stay in sync with the first.

## Minimize Reader Load

Reader load is the work a reader must do to understand code. It has two
independent axes: layers to trace between the question and the answer, and
hidden or mutable state to hold in their head. Guard both.

- Collapse layers that only forward: wrappers with one caller, adapters with
  no second implementation, pass-through methods. Inline them.
- Shrink state scope: returns over mutations, locals over fields, fields
  over module state, module state over globals. Derive instead of sync.
- Name an invariant once at the boundary, not in every consumer.

The test: can a new reader answer "where does X come from?" and "what can
change X?" in under 30 seconds? If not, cut layers or cut state.

## Boundary Discipline

Validate, narrow types, and handle errors where data crosses a system
boundary (CLI args, config files, external APIs, network). Inside, trust the
types: no re-validation and no redundant nil checks. Parse raw data into
domain types at the boundary, and keep transport and framework types out of
the public surface. Business logic lives in pure functions with no framework
dependencies. The shell that calls them is thin.

Two tests. Is this data crossing a boundary right now? If not, the
validation is redundant. Can this be a pure function the shell just calls?
If yes, extract it.

## Type System Discipline

Make the compiler reject impossible states, mismatched primitives, and
unhandled variants.

- **Brand semantic primitives.** If two arguments share a primitive type but
  mean different things, give each its own type. Validate once at creation.
- **External data is untyped until parsed.** JSON, RPC payloads, CLI args,
  config, environment variables, and database rows go through a parse
  function at the boundary that returns the typed model.
- **Derive types from authoritative schemas.** When a schema file owns a
  shape, derive the type from it instead of hand-rolling a parallel one.

## Make Operations Idempotent

Design every state-changing operation to converge to the correct state
however many times it runs and wherever the previous run stopped.

Derive each step from the state that exists, not from what the previous run
meant to do. Read the current state, compare it to the goal, and apply only
the difference.

Anything a run leaves behind (a lock, a temporary file, a half-written
record, a claimed job) must be recognizable as stale by the next run, by
evidence that holds wherever the previous run could have stopped. Write to a
temporary path and rename it into place.

The test: what happens if this runs twice? What if the previous run crashed
at every possible point? If the answer depends on what was left behind, add
a reconciliation step.

## Build the Lever

When the work isn't trivial, build the tool that does it (a codemod, script,
generator, or rerunnable check) instead of doing it by hand. The bar is
triviality, not repetition. Skip the tool only for a couple of obvious edits.

- Do the first unit by hand, then build the tool and prove it by rerunning
  it on that unit. Make it safe to rerun.
- A deterministic tool beats fan-out. When you do fan out, write the recipe,
  the verification contract, and the fences as one skill the delegates read
  and cannot edit.
- Applying this produces a file. No script, codemod, generator, or delegate
  skill in the diff means you didn't apply it. Commit it when the work
  outlives the session.
- Build the smallest script that does or proves the job, never a framework.