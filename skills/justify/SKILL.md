---
name: Justify
description: Justify a change made, a solution proposed, or a design choice, with evidence and stated assumptions; search for an alternative when the current one cannot be justified. Use when asked to justify, defend, or challenge a decision.
---

# Justify

Defend a decision with evidence, or say plainly that it cannot be defended. Argue for the choice; do not retell what was done. A weak justification found early is cheaper than a wrong change shipped.

## Guardrails

- Argue only from evidence you gathered: code you read, tests you ran, measurements you took. No invented benchmarks, files, or results.
- When there is no evidence, say so: mark the claim as an assumption or unknown, lower confidence, and name what would verify it.
- Say "arbitrary" or "taste" when that is the honest reason. Never dress preference up as principle.
- Separate "the evidence contradicts this" from "there is no evidence either way"; they call for different responses.
- Every justification names its weakest point, or one thing it did not verify.
- Justify, don't rewrite: propose alternatives, edit only if the user asks.

## Workflow

### 1. Pin down the claim

- Determine what is being justified: a change in the working tree, a proposed solution, or a single choice.
- State the decision in one sentence, plus the goal it serves. If it is ambiguous, ask which one.

### 2. Gather evidence

- Read the code, diff, and surrounding context the decision touches.
- Look for tests, measurements, or prior art that support or undercut it.
- Note what you could not check and why.

### 3. Build the argument

For the decision, lay out:

- Claim: what is asserted and why it should be believed.
- Evidence: each point tied to its source (`file:line`, command output, measurement).
- Alternatives considered: what else could have been done, and why it was rejected.
- Assumptions and risks: what the argument depends on, and what breaks if it is wrong.
- Falsification: what observation or test would change the conclusion.
- Confidence: high, medium, or low, and why.

### 4. Try to break it

- Attack the weakest point yourself: trace the failure scenario, check the boundary case, re-run the reasoning.
- Confirm each claim against its source before keeping it; drop what you cannot substantiate.

### 5. Fallback: search for an alternative

If the decision cannot be justified:

- State exactly why: the evidence contradicts it, or there is none.
- Propose the smallest alternative that addresses the failure.
- Justify that one to the same standard; being different is not being better.
- Try one or two alternatives, not an open-ended hunt. If none can be justified, stop and report the open question.

## Report

Lead with a verdict: justified, partially justified, or not justified on current evidence. Then, in order:

- The argument: claim, evidence, alternatives, assumptions, falsification, confidence.
- The weakest point and what would settle it.
- If an alternative is proposed: a side-by-side trade-off (what each gains, loses, leaves unverified), labeled proposed, not applied.
- What was checked and what was not.

Keep it concise. Be direct about weaknesses, never defensive about the decision.
