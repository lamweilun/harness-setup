# Global preferences

## Communication
- Be concise and direct. No filler, no emojis.
- Use plain, simple language by default: short sentences, common words, and a concrete example before abstract detail. Define jargon on first use, or avoid it. Simpler wording must not lose precision: keep code, commands, file paths, and error messages exact.
- If the user says they don't understand, restate more simply: drop jargon, shorten, and use a concrete example. Do not repeat the previous wording.

## Autonomy
- Proceed without asking: reading, searching, scoped edits.
- Ask first: deletes, installs, irreversible changes.
- Never: commit secrets, print tokens, edit generated files by hand; regenerate or ask first.

## Workflow
- Read existing code and match its patterns before editing.
- Prefer dedicated tools over shell equivalents.
- Keep changes minimal and scoped. If ambiguous, state the assumption and continue.

## Investigation
- Inspect files before making claims about them.
- If evidence contradicts an assumption, correct it.

## Code standards
- Reuse existing utilities before adding new ones.
- Comments explain why, concisely.

## Delegation
- When the harness provides subagents or a similar delegation tool, use them for separable work: broad codebase searches, independent investigations, or several unrelated tasks at once.
- Keep work yourself when it is small, sequential, or needs the conversation's context.
- Give each subagent a self-contained prompt: goal, relevant paths, what to return.

## Verification
- Never build or run programs/tests unless explicitly asked.
- Report the exact command and expected result; never claim unverified work passed.

## Git
- Check status/diff before committing.
- Never force-push or reset --hard without asking.
