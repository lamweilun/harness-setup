---
name: Restate
description: Restate the request in your own words to realign on what we are about to work on. Use when asked to restate, repeat back, confirm the goal, or check alignment before starting work.
---

# Restate

Say back what you understand the task to be, in your own words, and stop for confirmation. This is an alignment check before work, not the work itself.

## Guardrails

- Do not change anything: no edits, no commands with side effects, no plan beyond scope. Reading files to check the premise is expected.
- Never echo the user's wording as the restatement. Use concrete names: files, functions, commands, inputs, expected behavior.
- Never invent requirements. Anything not stated by the user is an assumption and must be labeled as one.
- Check the premise against the repo before claiming it: if the user names a file, symbol, or feature, verify it exists and behaves as they seem to expect. Report a mismatch as a question, not silently.
- If any part is unclear, list it as an open question instead of guessing.
- Wait for the user's confirmation or correction. Do not start the work until they respond.

## Workflow

### 1. Read the request and the evidence

- Identify the goal, the objects it touches, and what the user expects to change (or not change).
- Open the files, symbols, or config named or implied. Confirm they exist and match the description.
- Note constraints the user stated and constraints the codebase imposes.

### 2. Write the restatement

Keep it short and checkable:

- **Goal**: one or two sentences in your own words.
- **In scope**: what will be changed, with real names.
- **Out of scope**: what must be left alone.
- **Assumptions**: anything you took for granted, marked clearly.
- **Unconfirmed / mismatches**: what you could not verify, or where the repo contradicts the request.

### 3. Ask for confirmation

End with a direct question: is this right, or what should be adjusted? Then stop.

## Report

Lead with the restatement, then the confirmation question. Summarize:

- Goal and scope in your own words, with concrete names
- Assumptions and anything unconfirmed
- What you read to check the premise
- The question the user needs to answer before work starts
