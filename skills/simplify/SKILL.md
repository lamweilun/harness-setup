---
name: Simplify
description: Deduplicate and simplify code while preserving behavior. Use when asked to simplify, clean up, deduplicate, or refactor code, or before reporting a non-trivial implementation.
---

# Simplify

Reduce duplication and complexity without changing behavior, public interfaces, or scope. Make the smallest coherent change a reviewer can verify.

## Before finishing your own change

- Reread the full diff with fresh eyes.
- Remove code for optional or unrequested behavior, duplicate paths, dead code, and helpers with one trivial caller.
- Keep required guards, validation, and behavior the user asked for.
- Prefer the existing path over a new parallel one.
- If nothing can be removed, say nothing about simplification; proceed with the normal report.

## Guardrails

- Preserve behavior, APIs, exports, error messages, ordering, and side effects unless the user explicitly approves a change.
- Don't mix simplification with features, bug fixes, reformatting, or unrelated refactors; one coherent concern per change.
- Follow existing patterns and reuse utilities. Add no new dependencies, frameworks, or speculative abstractions.
- Edit source files, not generated ones. Preserve `why` comments, invariants, license headers, and other load-bearing notes.
- Stop and ask before merging code with different owners or lifecycles, or changing a public API, semantics, or performance-critical path.

## Workflow

### 1. Understand the scope

- Read the target and its callers. Identify intended behavior, edge cases, and side effects that must not change.
- Note existing tests covering the code; don't claim coverage that doesn't exist.
- Match surrounding style; don't reformat untouched code.

### 2. Find duplication and needless complexity

- Exact or near-exact copies of functions, blocks, queries, validation, or error handling differing only in literals.
- Repeated constants, configuration, or lookup logic.
- Dead or unreachable code, unused parameters, redundant conditions.
- Deep nesting, long condition chains, nested ternaries, booleans expressible directly.
- Wrapper layers and helpers that add indirection without hiding complexity.

### 3. Judge each candidate before merging

- Merge only duplication with the same reason that will change together. Coincidental similarity is not duplication; leave copies with different purposes or likely divergence alone.
- Extract a shared helper only when it removes real duplication and has one clear responsibility. Prefer inlining a trivial single-caller helper that hides nothing.
- Prefer a small shared helper over a generic framework; parameterize only values that actually vary.

### 4. Refactor in small, verifiable steps

- Change one problem at a time, keeping code working after each step.
- Flatten nesting with guard clauses and early returns where they make the normal path read top to bottom.
- Replace repeated branches with a data structure or lookup when genuinely clearer, not merely shorter.
- Remove dead code and redundant checks; consolidate duplicated constants.
- Split functions only at meaningful phase boundaries; keep names precise; comments explain why, not what.
- Keep public interfaces stable by default. If an interface change is needed, get approval first and update all callers in the same change.

### 5. Verify behavior is preserved

- Review the full diff; every change should be simplification, with no incidental behavior, formatting, or scope changes.
- Trace changed branches through edge cases: empty or null input, error paths, boundary values, ordering assumptions.
- Run existing relevant tests if the user's instructions allow, and report the exact command and result. If not run, say so with the exact command the user can run; never claim unverified work passed.

### 6. Report

Summarize concisely:

- Duplication removed and helpers extracted, inlined, or deleted
- Files changed, grouped by coherent change
- Duplication intentionally left in place, and why
- Checks run and results, or checks not run with the exact command
