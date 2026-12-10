---
name: Document
description: Write or update project documentation grounded in the actual code. Use when asked to document a feature or module, write or update a README, or add setup or usage instructions.
---

# Document

Write documentation that matches what the code actually does, in the place
and style the project already uses. Make the smallest update that covers
what was asked.

## Guardrails

- Ground every claim in files you inspected: code, tests, config, and
  existing docs. Never invent behavior, flags, paths, requirements, or
  limitations.
- Find the existing docs first. Update in place where a home already
  exists; create a new file only when nothing fits.
- Follow the project's existing doc location, format, headings, and
  naming. Add no new doc framework, tooling, or directory structure
  without asking.
- Keep scope to the asked topic. Do not rewrite, reorganize, or reformat
  unrelated docs in the same change.
- Edit source docs, not generated ones. If a doc is generated, regenerate
  it from its source or stop and ask.
- Keep `why` comments in code as-is. This skill is for project docs
  (README, guides, API/user docs), not routine code comments.
- Stop and ask before deleting docs, restructuring a docs section, or
  documenting something internal or experimental as if it were public.

## Workflow

### 1. Find the existing docs and the audience

- Locate the relevant README, `docs/` tree, or doc comments, and search
  for existing mentions of the topic so nothing is duplicated.
- Identify the audience from the request and the existing doc: user,
  developer, or contributor. Match that doc's level of detail.

### 2. Ground the docs in the code

- Read the implementation, its tests, and its config. Use the real names
  of functions, flags, files, and settings.
- Copy setup steps, commands, and examples from code, tests, or config
  where they exist. Mark any placeholder value clearly as a placeholder.
- If the code and the old docs disagree, say so in your report. Document
  the code's current behavior unless the user says otherwise; do not
  silently pick one.

### 3. Decide placement and structure

- Prefer adding or revising a section in the doc that already covers the
  topic closest to it.
- Keep headings and structure consistent with the surrounding doc. A new
  file gets the smallest structure that holds the content.

### 4. Write

- Lead with what it is and how to use it. Put a concrete example early,
  before detail.
- Use short sentences and plain words. Define a term the first time it
  appears, then use it consistently.
- Document prerequisites, inputs and outputs, and limits or failure
  modes only when they are real, verified, and relevant to the reader.
- Keep code blocks working: real commands, correct flags, valid syntax,
  and a language tag where the format supports one.
- Say what changed and why it matters, in the order a new reader needs
  it. Cut anything that repeats what the code or a neighboring doc
  already says.

### 5. Verify

- Re-read the full diff. Confirm every name, path, command, and link
  exists and points where it claims. Check relative links resolve.
- Confirm code examples match the current API: names, argument order,
  and return values.
- Run an existing docs build or link check only if the project's rules
  allow running it, and report the exact command and result. If nothing
  was run, say so and give the exact command the user can run; never
  claim unverified work passed.

### 6. Report

Summarize concisely:

- Files created or changed, and what each now documents
- Claims you could not verify, and any code/docs disagreements found
- Checks run and their results, or checks not run with the exact command
