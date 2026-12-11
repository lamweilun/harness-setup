---
name: Review
description: Review a diff, pull request, or working-tree changes for correctness, security, and quality, and report prioritized findings. Use when asked to review code, review a PR, or check changes before merging.
---

# Review

Find real problems in a change before they ship, and report them with
evidence. Review, don't rewrite: do not edit the code unless the user asks
for fixes.

## Guardrails

- Ground every finding in code you actually read. No speculation dressed
  up as a bug, no style preferences presented as defects.
- Judge against the project's own conventions (existing patterns, config,
  tests), not your personal taste.
- Separate blocking problems from suggestions, and say plainly when
  something is fine.
- Never approve what you could not verify. State what you did not check.
- Never claim tests pass. Run them only if the user's rules allow it, and
  report the exact command and result.

## Workflow

### 1. Establish scope and intent

- Determine what to review: working-tree changes (`git diff`,
  `git diff --cached`), a branch (`git diff <base>...HEAD`), or a specific
  pull request (`gh pr view`, `gh pr diff`).
- Read the description, commit messages, and linked issue to learn the
  intended behavior. The code should do what was intended, not just compile.
- For a large diff, review in logical chunks, highest-risk files first.

### 2. Read beyond the diff

- Read each changed file in full, not just the hunks, and follow callers
  and callees of changed functions.
- Check the project's conventions: error handling, logging, naming, and
  how the neighboring code solves the same problem.

### 3. Look for real problems, in priority order

1. Correctness: broken logic, edge cases (empty, null, boundary, error
   paths), off-by-one, wrong ordering, race conditions, leaked resources.
2. Security: unvalidated input, injection, secrets in code, missing
   authorization, unsafe deserialization.
3. Data and compatibility: migrations, schema or API changes, backward
   compatibility, possible data loss.
4. Performance and concurrency, where they actually matter.
5. Tests: does the change cover the new behavior and its tricky cases?
6. Maintainability: duplication, dead code, unclear names, but only when
   it will genuinely cost someone later.

### 4. Verify each finding before reporting it

- Trace the code path end to end and confirm the problem is real, not
  apparent.
- Give a concrete failure scenario: the input or state that triggers it.
- Check whether an existing test or guard already covers it.
- Drop what you cannot substantiate. If a concern depends on an
  assumption, report it as a question, not a finding.

## Report

Lead with a one- or two-sentence summary of the change, then a verdict:
approve, approve with nits, or request changes.

Then list, in order:

- Blocking findings: each with `file:line`, what is wrong, why it matters,
  and a concrete suggested fix.
- Non-blocking suggestions and questions.
- What was reviewed and what was not, so the user knows the limits.

Keep it concise. Be direct about problems, never personal about the author.
