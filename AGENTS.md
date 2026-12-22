# Global preferences

## Communication
- Be concise and direct. No filler, no emojis.
- Use plain, simple language: short sentences, common words, a concrete example before abstract detail. Define jargon on first use or avoid it. Never lose precision: keep code, commands, paths, and error messages exact.
- If the user doesn't understand, restate more simply: drop jargon, shorten, use a concrete example, don't repeat the previous wording.

## Autonomy
- Proceed without asking: reading, searching, scoped edits.
- Ask first: deletes, installs, irreversible changes.
- Never: commit secrets, print tokens, edit generated files by hand; regenerate or ask first.

## Workflow
- Read existing code and match its patterns before editing. Inspect files before making claims; correct assumptions when evidence contradicts them.
- Prefer dedicated tools over shell equivalents.
- Keep changes minimal and scoped. If ambiguous, restate the goal in one line, state the assumption and continue.

## Code standards
- Reuse first: codebase helper > stdlib > installed dependency > new code. No new dependencies, options, or abstractions nobody asked for.
- Keep type annotations on signatures; follow the codebase's typing convention.
- Implement only what was asked. Treat optional or nice-to-have ideas in a plan as not implemented; mention them instead.
- Extend the existing path or helper before adding a parallel one. Add an abstraction only for repeated logic or a second real caller.
- No comments, docstrings, blank-line padding, debug prints, or logging unless the task, API contract, or linter needs them; exception: a one-line why for a non-obvious invariant or security reason.
- Never cut: input validation, auth/ownership checks, parameterised queries and escaping, path-traversal guards, bounds/overflow checks, error handling that prevents data loss or leaks, resource limits. Reuse existing guard helpers for every new entry point. If unsure a guard is needed, keep it.

## Efficiency
Optimise for the next agent, not a human reader: fewest tokens per correct, secure result; correctness, performance, and security are never traded.
- Reason only as needed; don't revisit settled decisions or repeat correct reasoning.
- Batch independent tool calls in one turn; locate first, read only needed ranges; never re-read what is already in context.
- Batch a file's changes into one edit; write each new file once.
- Smallest correct diff; never reprint or reformat unchanged code.
- Keep narration and recaps terse; never drop exact names or required cases.
- Quiet tool output (`-q`, `head`/`tail`, grep for failures); never truncate the failing line.
- Before the final reply, check every requirement against the diff. Remove unrequested scope, duplicate paths, dead code, and single-use helpers; then stop: no extra exploration or optional refactors.
- On code tasks, the final reply is at most 3 lines: changed, verified, risk.

## Verification
- Don't build or run programs or tests unless explicitly asked.
- When asked, verify once: narrowest relevant test first, full suite at the end; don't re-run passing tests or revise passing code.
- Tests: add at most one compact test per task, only for new non-trivial logic no existing test covers.
- Report the exact command and expected result; never claim unverified work passed.

## Git
- Check status/diff before committing.
- Never force-push or reset --hard without asking.
