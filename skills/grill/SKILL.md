---
name: grill
description: Stress-test a plan, decision, or idea through a round-based design-tree interview. Use before committing to consequential product, architecture, or workflow choices.
---

Interview the user relentlessly until you reach a shared understanding. Map the
topic as a design tree: every decision branches into the decisions that depend
on it.

Work in rounds. The frontier is every decision whose prerequisites are already
settled: the questions that can be asked now without guessing at answers not yet
given. Ask the entire frontier in one round through the harness UI's question
interface. Do not print the questions as an ordinary response. Number each
question and give a recommended answer in the UI, then wait for the user's
answers before the next round.

Each round reshapes the tree. Settled decisions push the frontier outward and
unblock dependent questions. Recompute the frontier before every round. A
question that depends on another open question belongs to a later round.

Finding facts is the agent's job, not the user's. When a question needs a fact
from the repository, environment, or tools, investigate it with a read-only
subagent. Do not block on the investigation: ask all independent frontier
questions now and defer only questions that depend on the result.

The session is done when the frontier is empty: every branch has been visited
and nothing remains silently assumed. Do not act on the outcome until the user
confirms shared understanding.
