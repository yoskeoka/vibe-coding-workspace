# Spec: Dogfood Global `ww` in the Workspace Workflow

## Goal
Make the workspace workflow use the globally installed `ww` CLI as the default operator path for branch/worktree creation and task startup so the workspace continuously dogfoods the real released tool.

## Scope
- Workspace-level workflow docs and skill contracts
- Day-to-day planning and execution entry points for the workspace repo and child repos
- Failure handling and issue filing when `ww` behaves unexpectedly during normal use

## Requirements

### 1. Default operator path
- Normal workflow entry points MUST use the globally installed `ww` binary, not `git switch -c`, to start plan or execution work.
- From the target repo root, the default startup flow is:
  - `ww create <type>/<name>`
  - `cd "$(ww cd <type>/<name>)"`
- From the workspace root when targeting a child repo, the default startup flow is:
  - `ww create --repo <repo> <type>/<name>`
  - `cd "$(ww cd --repo <repo> <type>/<name>)"`
- Workflow docs and handoff prompts MUST prefer the stable released global binary. They MUST NOT default to `go run ./cmd/ww`, a repo-local dev build, or raw git branch creation.

### 2. Workflow touchpoints
The workflow must eventually describe `ww` usage consistently anywhere it currently creates a branch or starts task execution.

This execution change defines the required operator-facing touchpoints to align now:
- `AI_WORKFLOW.md` branch setup plus Step 1/2/3 examples
- `AGENTS.md` branch rules and "start new feature / fix a bug" recipes
- `docs/specs/triage-tasks.md` handoff prompt contract
- `README.md` operator-facing workflow summary
- `skills/plan-execution/SKILL.md`
- `skills/execute-task/SKILL.md`
- `skills/triage-tasks/SKILL.md`
- `skills/plan-project/SKILL.md`
- `skills/review-task/SKILL.md`
- `skills/manage-workflow/SKILL.md`
- `tools/workflow-lint.sh` guidance for workflow-facing raw-git startup wording

### 3. Parallel task operator experience
- Each active task SHOULD get its own `ww` worktree. Operators SHOULD avoid reusing the primary checkout as a task branch sandbox.
- `ww list` is the canonical view of active worktrees across the workspace.
- `ww cd` or `ww i` SHOULD be used to navigate existing worktrees instead of manual path guessing.
- If `ww create` reports that the branch or target path already exists, the operator MUST treat that as a branch/worktree contention signal:
  - inspect with `ww list`
  - resume the existing worktree if it is the intended task
  - otherwise create a new branch name rather than repurposing the existing one silently
- Cleanup flows SHOULD prefer `ww list --cleanable` and `ww clean` so post-merge cleanup also dogfoods `ww`.

### 4. Boundary between stable dogfooding and `ww` development
- For normal workspace and child-repo work, use the globally installed released `ww`.
- When the task is to change `ww` itself, the released global `ww` remains the default tool for creating the worktree that will hold the `ww` change.
- Use the latest in-repo `ww` build only when:
  - developing or testing unreleased `ww` behavior inside `ww/`
  - reproducing, debugging, or verifying a `ww` bug or regression
- Other workflow docs MUST NOT require unreleased `ww` behavior to start ordinary planning or execution in non-`ww` repos.

### 5. Failure handling
- If `ww` is missing, outdated, or fails before a task can start, treat that as a workflow problem to resolve explicitly, not as incidental friction to ignore.
- Stop and capture the problem when `ww` blocks required worktree lifecycle operations such as create, navigate, remove, or clean and there is no already-documented safe workaround.
- Raw git fallback is allowed only when one of these is true:
  - the task is explicitly about debugging `ww`
  - continuing without fallback would strand unrelated high-priority work
  - the failure is already captured and the fallback is documented in the handoff, plan, or issue
- When raw git fallback is used, the workflow MUST still record that `ww` failed and why the fallback was necessary.

### 6. `ww` issue filing policy
- Unexpected `ww` bugs, workflow friction, or confusing behavior discovered during normal workflow use are first-class outputs and SHOULD be filed back to `ww`.
- The filing target may be a GitHub issue, a `ww` execution plan, or a `ww` local issue file, depending on the next action, but the finding MUST be recorded somewhere durable.
- Workflow docs and skills that mention fallback handling SHOULD point operators to this checklist instead of inventing ad-hoc evidence requirements.
- A recorded `ww` issue MUST include:
  - `ww` version and install path if known
  - exact command
  - current working directory and target repo
  - expected behavior
  - actual behavior
  - relevant stderr/stdout
  - whether a raw git fallback was used
  - impact on the blocked workspace task

### 7. Workflow lint guard
- `tools/workflow-lint.sh` SHOULD warn when changed workflow-facing docs or skills reintroduce raw startup commands such as `git fetch origin` plus `git switch -c` in places that are supposed to dogfood the global `ww` binary.
- The warning scope MUST cover the migrated operator-facing touchpoints in this spec:
  - `AI_WORKFLOW.md`
  - `AGENTS.md`
  - `README.md`
  - `skills/plan-execution/SKILL.md`
  - `skills/execute-task/SKILL.md`
  - `skills/triage-tasks/SKILL.md`
  - `skills/plan-project/SKILL.md`
  - `skills/review-task/SKILL.md`
  - `skills/manage-workflow/SKILL.md`
- This finding is a `fixable` workflow-linter warning because it is usually resolved by rewriting the changed doc or skill back to the standard `ww` startup wording.
- Operators SHOULD resolve it before push/PR unless an explicit human instruction conflicts or the warning is a clear false positive.
- The warning remains non-blocking; it does not need to fail the push.

## Non-Goals
- Replacing git for all low-level operations inside `ww`
- Requiring unreleased `ww` features before the workflow can function
- Eliminating every emergency fallback path on day one

## Recorded dogfooding observations

### 2026-10-14: `ww list` produced no output

- Binary: `ww version 0.5.4` at `/home/linuxbrew/.linuxbrew/bin/ww`.
- Exact command: `rtk ww list`.
- Working directories: the workspace root and its `reversi-adventure` child
  repository, targeting the active worktrees in this workspace.
- Expected: list active worktrees and return.
- Actual: no stdout or stderr and no exit after more than 30 seconds from the
  workspace root and more than 15 seconds from the child repository. Both
  invocations were interrupted with Ctrl+C (exit code 130).
- Fallback: none. `rtk ww create --repo reversi-adventure
  docs/efficiency8-closeout-update` succeeded, so the required task worktree
  could still be created without raw Git branch creation.
- Impact: listing existing worktrees was unavailable during the task; fresh
  worktree creation and the requested documentation work continued.

### 2026-12-18: `ww list` stalled and `ww remove` rejected a submodule worktree

- Binary: `ww version 0.5.5` at `/home/linuxbrew/.linuxbrew/bin/ww`.
- Exact commands: `ww list`; `ww remove --repo ai-arena --keep-branch feat/scoped-rust-lint`.
- Working directory: the workspace root. The target was
  `.worktrees/ai-arena@feat-scoped-rust-lint`, a clean AI Arena worktree with
  the `.claude/vendor/workflow` submodule.
- Expected: list the active worktrees, then remove the target worktree while
  retaining its branch.
- Actual: `ww list` produced no stdout or stderr and had not returned after
  about 40 seconds; it was interrupted with Ctrl+C (exit code 130). `ww remove`
  failed with `Git cannot remove worktrees containing submodules` and printed
  a manual `rm -rf` cleanup suggestion.
- Fallback: `ww remove --repo ai-arena --keep-branch --force
  feat/scoped-rust-lint` succeeded. No raw Git cleanup was used. The saved
  implementation commit was preserved and a fresh worktree was created from
  the updated `main`.
- Impact: worktree cleanup and recovery took extra steps, but the implementation
  was not lost and work continued in a fresh worktree.

These entries record observed behavior only; causes and tool-level resolutions
may remain unknown.
This records observed behavior only; the cause and resolution are unknown.

### 2026-12-21: `ww list` hung again at the workspace root

- Binary: `ww version 0.5.5` at `/home/linuxbrew/.linuxbrew/bin/ww`.
- Exact command: `ww list`.
- Working directory and target repo: the workspace root at
  `/home/yoske/src/github.com/yoskeoka/vibe-coding-workspace`.
- Expected: list active worktrees and return.
- Actual: two invocations produced no stdout or stderr and did not exit after
  more than 30 seconds and 15 seconds respectively. Both were interrupted with
  Ctrl+C (exit code 130).
- Fallback: `ww create -q fix/kb-pr-204-conflict-resolution` and `ww cd
  fix/kb-pr-204-conflict-resolution` both succeeded. Git fetch, pull, and merge
  commands were used to synchronize and resolve PR #204; no raw Git worktree
  creation or navigation fallback was needed.
- Impact: the active-worktree listing was unavailable, but the required fresh
  worktree could be created and used.
