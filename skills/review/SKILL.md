---
name: Review
description: Review a diff, PR, or working-tree change by solution unit: reconstruct intent, make the strongest grounded case that the implementation is correct, probe its assumptions, scrutinize design decisions and suggest alternatives, and report issues with a validity verdict per unit. Use when asked to review code, a PR, or changes before merging.
---

# Review

Validate each implemented feature, bug fix, or solution on its own terms. Understand it first, make the strongest grounded case that it is correct, then look for what breaks that case. Review, don't rewrite: propose fixes, edit code only if the user asks for fixes.

## Guardrails

- Ground every claim in code you read, tests you ran, or measurements you took. No speculation as defects, no style preferences as defects.
- Judge against project conventions and stated intent (issue, PR description, commit message), not personal taste or the author's framing alone.
- Design decisions are in scope: judge them by their consequences (what they cost, what they make hard, what requirements they fit or block), not by taste. A design flaw with a concrete cost is a real finding; a way you would merely have written it is not.
- Tag every claim: verified (`file:line`, test, command output), assumed, or unknown.
- A defense clears a concern only when it cites a real guard, test, caller constraint, or invariant, and you checked it. "Probably intended" never clears; an unverified claim never clears; a material unknown becomes a question or blocking finding, not an approval.
- Never claim tests pass unless the user's rules allow running them; report the exact command and result.
- Never approve what you couldn't verify. State what was not checked and why.
- Separate blocking problems from suggestions; say plainly when something is fine.
- Match depth to risk: trivial units get a quick pass, high-risk units get the full process.
- Review, don't rewrite: edit code only if the user asks for fixes.

## Workflow

### 1. Establish scope and units

- Determine what to review: working tree (`git diff`, `git diff --cached`), a branch (`git diff <base>...HEAD`), or a PR (`gh pr view`, `gh pr diff`).
- Read the description, commit messages, and linked issue for intended behavior. Code should do what was intended, not just compile.
- Split the change into cohesive units: one feature, bug fix, or solution each. Group small related changes; do not lump unrelated intents together. Review highest-risk units first.
- If there are too many distinct units to review fully, review the riskiest first, list the skipped units, and say the report is partial.

### 2. Gather context per unit

- Read each changed file in full, not just hunks, and follow callers and callees of changed functions.
- Read the tests that cover the unit; they often state intended behavior more precisely than code.
- Check project conventions: error handling, logging, naming, how neighboring code solves the same problem.
- Note relevant guards, invariants, config, data models, and external boundaries.
- If something required is unavailable (no issue description, inaccessible file, missing tests), record it under "Not checked" and do not guess.

### 3. Restate what the unit does

- In your own words, say what the implementation is about and what real path it takes: short, with real symbol and file names.
- A restatement may condense code; it may not introduce mechanisms that are not there. Verify each claim against the code before relying on it.
- If you cannot restate it confidently, say so. Confusion is a signal, not something to smooth over.
- Compare the restatement with the stated intent. A mismatch is a finding or a question.

### 4. Make the strongest case for the implementation

- Assume the author had a reason. State what must be true for the code as written to be correct: guards, invariants, caller constraints, tests.
- Check each of those assumptions against its source: open the caller, read the covering test, trace the path.
- Tag each point of the case verified, assumed, or unknown.
- Record the weakest point: the assumption with the least evidence. Use it to drive the probe.

### 5. Probe the case for problems

- Attack the weakest assumptions and the risks from the case: trace the failure scenario, check boundary, empty, null, and error paths.
- Search in priority order:
  1. Correctness: broken logic, edge cases, off-by-one, wrong ordering, races, leaked resources.
  2. Security: unvalidated input, injection, secrets in code, missing authorization, unsafe deserialization.
  3. Data and compatibility: migrations, schema/API changes, backward compatibility, data loss.
  4. Performance and concurrency, where they matter.
  5. Tests: does the change cover new behavior and tricky cases?
  6. Local code quality: duplication, dead code, unclear names, only when they will genuinely cost someone later. Structural design decisions are step 6.
- For every candidate issue, trace the code path end to end and give a concrete triggering input or state with `file:line`. Drop what you cannot substantiate.
- Drop a concern only when the defense clears it with verified evidence. When the answer is uncertain, keep it as a question, not a silent pass.

### 6. Scrutinize the design decisions

- Scrutinize the structural decisions that shape the unit: boundaries, data model, interfaces, state and ownership, abstraction level, error-handling strategy, dependencies, where the complexity lives.
- For each significant decision, state the strongest alternative a competent author would weigh (simpler, more general, or better matched to the project) and compare it with the current choice on concrete consequences: correctness risk, coupling, cost of future changes, fit with neighboring code and stated requirements.
- Ground each comparison in the codebase: existing patterns, invariants, callers, issue constraints. Check the alternative against the same constraints; do not assume it is cheaper than it is.
- If a decision is clearly bad — it carries a concrete cost or blocks a requirement, and no benefit offsets it — say so plainly. Do not soften it into a nit: make it a blocking issue and name the better alternative and why it wins.
- If a better alternative exists but the current choice works, report it as a non-blocking nit with the alternative and its trade-off.
- If several options are reasonable and the author's choice fits the project, say the design holds up and move on. Do not invent alternatives to look thorough.
- Trivial units get this scrutiny only when the change itself is a design choice (new interface, abstraction, or dependency).

### 7. Decide a verdict per unit

Use only these unit verdicts, plus non-blocking nits kept separate:

- `valid`: does the intended behavior, no blocking defect, no material unknown.
- `needs changes`: at least one blocking defect (including a clearly bad design decision) or material unknown.
- `unverified`: the verdict depends on context you could not access.

Derive the overall verdict mechanically:

- Any unit `needs changes` or material `unverified` -> `request changes`.
- Otherwise, any non-blocking nit -> `approve with nits`.
- Otherwise -> `approve`.

### Depth by risk

- Trivial units (rename, formatting, docs, obvious one-line fix): quick pass — restate, check for a concrete failure, report in one line. No full argument.
- Non-trivial units: full workflow.
- High-risk units (security, auth, data migrations or loss, concurrency, public APIs): always full workflow; check every assumption and expand the argument in the report if the verdict is not `valid` or confidence is low.

## Report

Lead with a one- or two-sentence summary and the overall verdict (`approve`, `approve with nits`, or `request changes`).

Then, per unit, highest-risk first:

```
Unit: <name> — <valid | needs changes | unverified>
What it does: <1-3 sentences, grounded>
Why it holds up: <strongest verified evidence; assumptions checked>
Design: <key decisions considered, strongest alternative weighed, whether the choice holds up; or "none of note">
Issues: <blocking: file:line, what is wrong, why it matters, trigger, suggested fix; design findings name the better alternative; or nits, questions, none>
Not checked: <what could not be verified and why>
```

- Trivial units may collapse to one line: unit, verdict, reason.
- Show the full justification only when the user asks, the verdict is not `valid`, confidence is low, or the unit is high-risk. Otherwise keep "Why it holds up" to a few lines.
- Lead each blocking issue with `file:line`, the failure scenario, and why it matters.
- End with what was reviewed and what was not.

Keep it concise. Be direct about problems, never personal about the author.
