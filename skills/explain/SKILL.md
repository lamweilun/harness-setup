---
name: Explain
description: Explain a codebase, module, file, or diff so a newcomer can follow it. Use when asked to explain how something works, walk through code, or onboard someone onto a project.
---

# Explain

Build an accurate mental model from the code itself, then walk the reader
through it from the big picture down to the details that matter.

## Guardrails

- Ground every claim in files you read. Never invent behavior, flow, or
  names; if something is unclear, say so instead of guessing.
- Match the reader's level, inferred from the request: a newcomer needs
  orientation and defined terms, a maintainer needs the edge cases and
  the reasons behind them.
- Explain what and why, not every line. Quote only the code that carries
  the point, with `file:line` references.
- Prefer concrete examples over abstract description. Use the project's
  own vocabulary, and define a term the first time it appears.
- Do not edit code unless asked. Explaining is not refactoring.

## Workflow

### 1. Establish the target and the goal

- Determine exactly what to explain: a whole repo, one module, one
  function, or a diff.
- Determine what the reader wants to do afterwards: read the code, fix a
  bug in it, extend it, or review it. That sets the depth.

### 2. Read before describing

- Start at the entry points (`main`, routes, exported APIs) and follow
  the real flow.
- Read the tests - they often state intended behavior more precisely
  than the code.
- Note config, data models, and external boundaries (network, files,
  database) as you meet them.

### 3. Build the story

- Lead with the purpose in one paragraph: what it does and when it runs.
- Then the architecture: the few components that matter and how data
  moves between them, before any detail.
- Then trace one real path end to end - a request, a command, a commit -
  naming files and functions as you go.
- Then the details worth knowing: invariants, edge cases, gotchas, and
  anywhere the code disagrees with its docs or comments.

### 4. Verify the explanation

- Re-read each claim against the code. Every function and file you name
  must exist and do what you said.
- If you traced a path, confirm it is the actual path, not an assumed
  one.

## Report

End with a compact map of what was explained:

- The target and its one-sentence purpose
- The main components and where each lives
- The key files to read next, in order
- Anything you could not verify, or found surprising
