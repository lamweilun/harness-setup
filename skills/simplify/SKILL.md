---
name: Simplify
description: Deduplicate and simplify existing code while preserving behavior. Use when asked to simplify, clean up, deduplicate, or refactor code for clarity.
---

# Simplify

Reduce duplication and complexity without changing behavior, public
interfaces, or scope. Make the smallest coherent change a reviewer can verify.

## Guardrails

- Preserve behavior, APIs, exports, error messages, ordering, and side
  effects unless the user explicitly approves a change.
- Do not combine simplification with features, bug fixes, reformatting, or
  unrelated refactors. Keep each change to one coherent concern.
- Follow existing patterns and reuse existing utilities first. Add no new
  dependencies, frameworks, or speculative abstractions.
- Edit source files, not generated files. Preserve comments that explain
  why, invariants, license headers, and other load-bearing notes.
- Stop and ask before merging code with different owners or lifecycles, or
  before any change to a public API, semantics, or performance-critical path.

## Workflow

### 1. Understand the scope

- Read the target code and its callers before editing. Identify the intended
  behavior, edge cases, and side effects that must not change.
- Note the existing tests covering the code, if any. Do not claim coverage
  that does not exist.
- Match the surrounding code's style. Do not reformat untouched code.

### 2. Find duplication and needless complexity

Look for:

- Exact or near-exact copies of functions, blocks, queries, validation, or
  error handling that differ only in literals.
- Repeated constants, configuration, or lookup logic.
- Dead or unreachable code, unused parameters, and redundant conditions.
- Deep nesting, long condition chains, nested ternaries, and booleans that
  could be expressed directly.
- Wrapper layers and helpers that add indirection without hiding complexity.

### 3. Judge each candidate before merging it

- Merge only duplication that exists for the same reason and will change
  together. Coincidental similarity is not duplication: leave code alone
  when the copies serve different purposes or are likely to diverge.
- Extract a shared helper only when it removes real duplication and keeps
  one clear responsibility. Prefer inlining a trivial helper that has a
  single caller and hides nothing.
- Prefer a small shared helper over a generic framework. Parameterize only
  the values that actually vary between callers.

### 4. Refactor in small, verifiable steps

- Change one duplication or complexity problem at a time, in an order that
  keeps the code working after each step.
- Flatten nesting with guard clauses and early returns where they make the
  normal path read top to bottom.
- Replace repeated conditional branches with a data structure or lookup
  when it is genuinely clearer, not merely shorter.
- Remove dead code and redundant checks. Consolidate duplicated constants
  to a single definition.
- Split a function only at meaningful phase boundaries. Keep names precise;
  comments explain why, not what.
- Keep public interfaces stable by default. If simplification requires an
  interface change, get approval first and update all callers in the same
  change.

### 5. Verify behavior is preserved

- Review the full diff and confirm every change is simplification, with no
  incidental behavior, formatting, or scope changes.
- Trace the changed branches through edge cases: empty or null input, error
  paths, boundary values, and ordering assumptions.
- Run the existing relevant tests if the user's instructions allow it, and
  report the exact command and result. If tests were not run, say so with
  the exact command the user can run; never claim unverified work passed.

### 6. Report

Summarize concisely:

- Duplication removed and helpers extracted, inlined, or deleted
- Files changed, grouped by coherent change
- Duplication intentionally left in place, and why
- Checks run and their results, or checks not run with the exact command
