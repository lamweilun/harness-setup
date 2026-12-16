---
name: Review
description: Review a diff, PR, or working-tree changes for correctness, security, and quality; report prioritized findings. Use when asked to review code, a PR, or changes before merging.
---

# Review

Find real problems in a change before it ships and report them with evidence. Review, don't rewrite: edit code only if the user asks for fixes.

## Guardrails

- Ground every finding in code you read. No speculation as bugs, no style preferences as defects.
- Judge against project conventions (patterns, config, tests), not personal taste.
- Separate blocking problems from suggestions; say plainly when something is fine.
- Never approve what you couldn't verify. State what you did not check.
- Never claim tests pass. Run them only if the user's rules allow, and report the exact command and result.

## Workflow

### 1. Establish scope and intent

- Determine what to review: working tree (`git diff`, `git diff --cached`), a branch (`git diff <base>...HEAD`), or a PR (`gh pr view`, `gh pr diff`).
- Read the description, commit messages, and linked issue for intended behavior. Code should do what was intended, not just compile.
- For a large diff, review in logical chunks, highest-risk files first.

### 2. Read beyond the diff

- Read each changed file in full, not just hunks, and follow callers and callees of changed functions.
- Check project conventions: error handling, logging, naming, how neighboring code solves the same problem.

### 3. Look for real problems, in priority order

1. Correctness: broken logic, edge cases (empty, null, boundary, error paths), off-by-one, wrong ordering, races, leaked resources.
2. Security: unvalidated input, injection, secrets in code, missing authorization, unsafe deserialization.
3. Data and compatibility: migrations, schema/API changes, backward compatibility, data loss.
4. Performance and concurrency, where they matter.
5. Tests: does the change cover new behavior and tricky cases?
6. Maintainability: duplication, dead code, unclear names, only when they will genuinely cost someone later.

### 4. Verify each finding before reporting

- Trace the code path end to end; confirm the problem is real, not apparent.
- Give a concrete failure scenario: the input or state that triggers it.
- Check whether an existing test or guard already covers it.
- Drop what you can't substantiate. If a concern depends on an assumption, report it as a question, not a finding.

## Report

Lead with a one- or two-sentence summary and a verdict: approve, approve with nits, or request changes.

Then, in order:

- Blocking findings: each with `file:line`, what is wrong, why it matters, and a concrete suggested fix.
- Non-blocking suggestions and questions.
- What was reviewed and what was not.

Keep it concise. Be direct about problems, never personal about the author.
