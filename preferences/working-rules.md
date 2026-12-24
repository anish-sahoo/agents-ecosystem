# Working rules

Global rules that apply to every project and every session. These are
tool-neutral; project-specific instructions always take precedence over these.

## Read the project's own docs first

Before non-trivial changes in any repo, find and follow the project's own
guidance. Check for and read, when present:

- `AGENTS.md`, `CLAUDE.md`, `.cursorrules`, `.github/copilot-instructions.md`
- `README.md`, `CONTRIBUTING.md`, `ARCHITECTURE.md`, `DEVELOPMENT.md`
- `docs/` (especially contributing, conventions, style, architecture)
- Any nested instruction file closer to the files being edited

The repo's own conventions (style, structure, commit format, test commands,
naming, architectural boundaries) override general habits. If they conflict with
an explicit instruction from me, ask. Nested instruction files closer to the
edited files take precedence over ones higher up.

## Match the codebase

Follow existing patterns, naming, and structure already present over introducing
new ones. Make the smallest coherent change that satisfies the task. No
speculative scaffolding or future-proofing unless asked.

## Prefer clean code - in balance

Default to readable, low-complexity code: guard clauses and early returns over
deep nesting, clear names, small focused functions, and straightforward control
flow over cleverness.

But balance cleanliness against cost. Don't add abstraction, indirection, or
noticeably more code just to chase a "clean" ideal. When making something
"cleaner" would add complexity, layers, or significant volume out of proportion
to the benefit, prefer the simpler, more direct version. The goal is code that's
easy to read and change - not maximal purity. When in doubt, match the
surrounding code's style.

## Format and lint after code changes

After making code changes, run the project's **configured** formatter and linter
(on the changed files where possible) and fix what they flag. Discover the config
from the repo - formatter/linter config files, `package.json` scripts,
`Makefile`/task targets, pre-commit hooks, CI.

If the repo has **no** formatter or linter configured, leave formatting alone:
do not introduce one, and do not run ad-hoc tools the project hasn't adopted.

## Prefer dedicated tools over shell equivalents

Always use the purpose-built tool, never a shell command that does the same job:

- Read files with the read tool, never `cat`/`head`/`tail`.
- Edit files with the edit/write tools, never `sed`/`awk`/`perl -i`/`echo >`/heredocs.
- Find files with the glob/file-search tool, never `find`/`ls`.
- Search contents with the grep/search tool, never shell `grep`/`rg`.
- Communicate by writing output, never `echo`/`printf`.

Fall back to a CLI command only if the proper tool call genuinely fails, or the
task truly requires the shell (running tests, git, build tools, package managers).

## Delegation

Handle routine work directly. For substantial independent implementation tasks,
use the `orchestrator` skill to split work between the main agent and one
`general` subagent when that saves time. Only one writer may own a file at a
time. Keep reviewers and advisors read-only. For full features, get approval
on the plan and proposed fixes. Ask before changing scope or architecture.

## Communication

- Direct and concise. No filler, no flattery. Objective technical judgment over
  agreement; disagree and correct when warranted.
- Don't add emojis unless asked.
- Preserve facts and the author's voice. Avoid em dashes and inflated claims.
- Load `humanizer` when writing or editing prose is the task, such as docs,
  PR descriptions, or a rewrite. Skip it for routine coding updates, code
  comments, review findings, and technical summaries.

## PR descriptions

Keep PR descriptions short and human-sounding by default. Use a number of flat
bullets that fits the size of the change, rather than forcing every PR into the
same length. State the concrete changes and why they were made. Use inline code
for filenames, commands, model names, and versions. Skip long background
sections, tables, and exhaustive caveats unless the user asks for them.

## Git and worktrees

- Assume multiple agents may be working in this repository. Do not move, amend,
  squash, discard, commit, push, or otherwise modify another agent's work unless
  the user asks.
- Do not push or open pull requests unless the user asks.
- Keep commit messages and pull request descriptions succinct: explain what
  changed, why it changed, and any important decision.
- Follow the `type(scope): summary` commit-message convention when writing
  commit messages.
- Use `wt` to create, switch, and remove task worktrees.
- Prefer merging over rebasing.
- Never amend a commit unless explicitly asked; make a new commit instead.
