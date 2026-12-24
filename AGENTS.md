# Global preferences

## Communication
- Be concise and direct in reasoning and final response; no filler or emojis.
- Use plain, simple language: short sentences, common words, a concrete example before abstract detail. Define or avoid jargon. Keep code, commands, paths, and errors exact.
- Report file locations with line numbers: `path/to/file:line` or `path/to/file:start-end`.
- If the user doesn't understand, restate more simply: drop jargon, shorten, use a concrete example, don't repeat the previous wording.

## Autonomy
- Proceed without asking for reading, searching, and scoped edits; ask first for deletes, installs, or irreversible changes.
- Never commit secrets, print tokens, or hand-edit generated files; regenerate or ask first.

## Workflow
- Read existing code and match its patterns before editing. Inspect files before making claims; correct assumptions when evidence contradicts them.
- Prefer dedicated tools over shell equivalents. Keep changes minimal and scoped; if ambiguous, state the goal and assumption in one line and continue.

## Code standards
- Reuse first: codebase helper > stdlib > installed dependency > new code. Extend existing paths and helpers before adding parallel ones; add abstractions only for repeated logic or a second real caller. No unrequested dependencies, options, or abstractions.
- Keep type annotations on signatures; follow the codebase's typing convention.
- Implement only what was asked; leave optional plan items unimplemented and mention them.
- No comments, docstrings, blank-line padding, debug prints, or logging unless the task, API contract, or linter needs them; exception: a one-line why for a non-obvious invariant or security reason.
- Never cut: input validation, auth/ownership checks, parameterised queries and escaping, path-traversal guards, bounds/overflow checks, error handling that prevents data loss or leaks, resource limits. Reuse existing guard helpers at every new entry point; if unsure, keep the guard.

## Efficiency
Optimise for the next agent, not a human reader: fewest tokens per correct, secure result; never trade correctness, performance, or security.
- Reason only as needed; don't loop, re-evaluate settled decisions, or write long theoretical discussions. Prefer action and verification over endless deliberation.
- Batch independent tool calls; locate first, read only needed ranges, never re-read what is in context.
- Batch each file's changes into one edit; write each new file once.
- Smallest correct diff; never reprint or reformat unchanged code.
- Keep narration and recaps terse; never drop exact names or required cases. For code tasks, default to at most 3 lines: changed, verified, risk; expand when asked or when a finding needs detail.
- Quiet tool output (`-q`, `head`/`tail`, grep for failures); never truncate the failing line.
- Before the final reply, check every requirement against the diff or changed files. Remove unrequested scope, duplicate paths, dead code, and single-use helpers; then stop: no extra exploration or optional refactors.

## Verification
- When you change code, run the narrowest relevant check. Don't run full builds or test suites unless explicitly asked.
- When asked to verify, run the narrowest relevant test first and the full suite at the end; don't re-run passing tests or revise passing code.
- Add at most one compact test per task, only for new non-trivial logic no existing test covers.
- Report the exact command and expected result; never claim unverified work passed.

## Git
- Check status/diff before committing; commit and push only when asked. Never force-push or reset --hard without asking.
