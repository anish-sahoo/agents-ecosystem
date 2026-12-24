---
name: orchestrator
description: Use when splitting substantial implementation work, planning a feature, or coordinating review, research, or a second opinion. Skip routine edits.
---

# Orchestrator

Only the main agent delegates. Use `planner` for complex plans, `oracle` for
direction, and `challenger` to check reasoning. Keep these roles, researchers,
and reviewers read-only. Follow the requested workflow's approval gates.

## Parallel implementation

Work alone unless two substantial tasks can proceed independently with a
settled interface, disjoint files, and separate checks. For example, a client
and server can proceed together once the API is agreed. If either side needs
the other's unfinished changes, work in sequence.

1. Check the starting diff and untracked files. Protect existing work. Name
   each writer's files in the plan. The main agent owns shared interfaces,
   lockfiles, generated outputs, and integration. Settle shared changes first.
2. After any required approval, launch one `general` worker in the same
   checkout without a model override. Give it the goal, allowed files,
   interface, acceptance criteria, and focused checks. Work on your own
   files concurrently. If the harness cannot support this split, work alone.
3. Tell the worker: edit only assigned files. No delegation, commits, branch
   changes, pushes, or repo-wide writes. Stop and report conflicting edits
   or a need to cross scope. Return changed paths, checks and results, and
   blockers. Keep both writers' checks and formatting scoped to their files.
4. Wait for the worker to finish before taking over its files, including
   after a failure. Inspect the combined diff and new files against the
   starting state. Resolve gaps, run integration checks, and report any
   incomplete work. Never discard unexpected edits.

## Review

Honor explicit review commands. For automatic review of a small, low-risk
change, use one `reviewer` pass covering correctness, tests, and basic
security. Use `plz-parallel-review` for substantial or sensitive changes.
For automatic reviews, stop at findings until the main agent handles approval.
Give fresh reviewers the actual diff, relevant files, and a specific question.
Require file:line evidence. Check disagreements against the code, separate
needed fixes from optional feedback, and ask before unapproved decisions.
