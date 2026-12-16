---
name: Explain
description: Explain a codebase, module, file, or diff so a newcomer can follow it. Use when asked to explain how something works, walk through code, or onboard someone onto a project.
---

# Explain

Build an accurate mental model from the code, then walk the reader from the big picture down to the details that matter.

## Guardrails

- Ground every claim in files you read. Never invent behavior, flow, or names; if unclear, say so instead of guessing.
- Match the reader's level from the request: a newcomer needs orientation and defined terms; a maintainer needs edge cases and the reasons behind them.
- Explain what and why, not every line. Quote only code that carries the point, with `file:line` references.
- Prefer concrete examples over abstract description. Use the project's vocabulary and define terms on first use.
- Don't edit code unless asked. Explaining is not refactoring.

## Workflow

### 1. Establish the target and goal

- Determine exactly what to explain: whole repo, module, function, or diff.
- Determine what the reader will do next (read, fix, extend, review); that sets the depth.

### 2. Read before describing

- Start at entry points (`main`, routes, exported APIs) and follow the real flow.
- Read the tests; they often state intended behavior more precisely than code.
- Note config, data models, and external boundaries (network, files, database) as you meet them.

### 3. Build the story

- Lead with the purpose in one paragraph: what it does and when it runs.
- Then architecture: the few components that matter and how data moves between them, before detail.
- Then trace one real path end to end (request, command, commit), naming files and functions.
- Then details worth knowing: invariants, edge cases, gotchas, and places code disagrees with docs or comments.

### 4. Verify the explanation

- Re-read each claim against the code: every function and file named must exist and do what you said.
- If you traced a path, confirm it is the actual path, not an assumed one.

## Report

End with a compact map:

- Target and its one-sentence purpose
- Main components and where each lives
- Key files to read next, in order
- Anything unverified or surprising
