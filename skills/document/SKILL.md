---
name: Document
description: Write or update project docs grounded in the code. Use when asked to document a feature or module, update a README, or add setup or usage instructions.
---

# Document

Write docs that match what the code does, in the project's existing place and style. Make the smallest update that covers what was asked.

## Guardrails

- Ground every claim in inspected files: code, tests, config, existing docs. Never invent behavior, flags, paths, requirements, or limitations.
- Find existing docs first; update in place where a home exists, create a file only when nothing fits.
- Follow existing doc location, format, headings, and naming. Add no new doc framework, tooling, or directory without asking.
- Keep scope to the asked topic; don't rewrite, reorganize, or reformat unrelated docs.
- Edit source docs, not generated ones. If generated, regenerate from source or stop and ask.
- Keep `why` comments in code as-is. This skill covers project docs (README, guides, API/user docs), not routine code comments.
- Stop and ask before deleting docs, restructuring a docs section, or presenting internal/experimental work as public.

## Workflow

### 1. Find existing docs and the audience

- Locate the relevant README, `docs/` tree, or doc comments; search existing mentions of the topic to avoid duplication.
- Infer the audience (user, developer, contributor) from the request and existing doc; match its detail level.

### 2. Ground the docs in the code

- Read the implementation, tests, and config. Use real names of functions, flags, files, and settings.
- Copy setup steps, commands, and examples from code, tests, or config where they exist; mark placeholders clearly.
- If code and old docs disagree, say so in your report. Document the code's current behavior unless the user says otherwise; never silently pick one.

### 3. Decide placement and structure

- Prefer adding or revising the nearest existing section for the topic.
- Match surrounding headings and structure; a new file gets the smallest structure that holds the content.

### 4. Write

- Lead with what it is and how to use it; put a concrete example early, before detail.
- Short sentences, plain words. Define a term on first use, then use it consistently.
- Cover prerequisites, inputs/outputs, and limits or failure modes only when real, verified, and relevant.
- Keep code blocks working: real commands, correct flags, valid syntax, a language tag where supported.
- Say what changed and why it matters in the order a new reader needs; cut anything code or a neighboring doc already says.

### 5. Verify

- Re-read the full diff. Confirm every name, path, command, and link exists and points where claimed; relative links resolve.
- Confirm code examples match the current API: names, argument order, return values.
- Run an existing docs build or link check only if project rules allow; report the exact command and result. If nothing ran, say so and give the exact command the user can run; never claim unverified work passed.

### 6. Report

Summarize concisely:

- Files created or changed, and what each documents
- Claims you could not verify, and code/docs disagreements
- Checks run and results, or checks not run with the exact command
