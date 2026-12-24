---
name: plz-ship
description: End-to-end feature loop with human approval gates - clarify, plan, implement, review, fix. The user approves at each gate.
args: true
---

Take the goal below from idea to reviewed implementation, running the full loop
but **stopping at every approval gate** so the user stays in control. Never skip
a gate. Never proceed past a gate without explicit approval.

Goal: $ARGUMENTS

## The loop

### Gate 0 - Clarify
Restate the goal in your own words. If scope, acceptance criteria, constraints,
or non-goals are unclear, ask focused questions. **Stop and confirm shared
understanding before planning.**

For consequential product, architecture, or workflow decisions, use the
`grill` skill before planning. Work through its rounds until the decision tree
has no unresolved frontier.

### Gate 1 - Plan (APPROVAL REQUIRED)
- Map the relevant code (read-only recon subagent if available).
- Use the `planner` subagent for a concrete plan: ordered steps, named files,
  acceptance criteria, risks, validation.
- For risky or ambiguous direction, run `oracle` over the plan first.
- Use `orchestrator` to decide if work can proceed in parallel. Include any
  proposed split, file owners, and shared interfaces in the plan.
- Present the plan and **ask the user to approve, adjust, or reject.** Do not
  write code until approved.

### Gate 2 - Implement
Follow the approved plan and `orchestrator` ownership rules. Validate the
combined changes before review. **Stop and ask** about any unapproved scope,
architecture, or product choice.

### Gate 3 - Review (APPROVAL REQUIRED on fixes)
- Follow `orchestrator` for review depth. Run the selected review through
  synthesis only, without `autofix`.
- Present the findings and **ask which fixes to apply.** Do not apply fixes
  before approval, including security fixes. If reviewers surface an
  unapproved decision, ask before acting.

### Gate 4 - Fix & verify
Apply the approved fixes. Re-review only if the fixes were substantial. Then
inspect the final diff yourself, run/confirm validation, and present a final
summary: what changed, validation evidence, anything deferred, and suggested
next steps.

## Rules
- Stop early if the user says so, or if a blocking decision needs them.
- Do not commit, push, or open a PR unless the user explicitly asks.
