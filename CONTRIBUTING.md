# Working agreement

This repository uses GitHub as the shared coordination layer for people and
coding agents working across machines.

## Invariants

- One task has one stable branch.
- One task branch has one active writer at a time.
- Every parallel task uses a separate worktree.
- The remote branch is the cross-machine checkpoint.
- A pull request is a review boundary, not a lock.
- The default branch changes only through a pull request.

Local worktree names and agent sessions are disposable. Do not encode a
machine, agent, or session identity in a shared branch name.

## Before editing

Read `AGENTS.md`, this file, and any more specific instructions in the area you
will change. Then inspect the repository:

```sh
git fetch origin --prune
git status --short --branch
git branch --show-current
git worktree list
```

Before synchronizing, understand any local changes. If the worktree is clean
and its branch has an upstream, use `git pull --ff-only`. Never reset, clean,
stash, switch, or reformat changes you did not create.

## Branches and worktrees

Use `<type>/<work-id>-<slug>` when a work ID exists, or `<type>/<slug>` for a
small untracked task. Common types are `feat`, `fix`, `docs`, `refactor`,
`test`, and `chore`.

Good:

```text
feat/123-wake-router
fix/20260812-login-timeout
docs/setup-guide
```

Avoid:

```text
alice-laptop-fix
claude-session-7
codex/new-feature
```

Create a new task from the current remote default branch, not a stale local
default branch:

```sh
git fetch origin --prune
git worktree add -b feat/123-wake-router ../project-wake-router origin/HEAD
git -C ../project-wake-router push -u origin HEAD
```

If the remote task branch already exists on a new machine:

```sh
git fetch origin --prune
git worktree add --track -b feat/123-wake-router \
  ../project-wake-router origin/feat/123-wake-router
```

If the local branch already exists, inspect `git worktree list` and reuse its
worktree. Git normally prevents one branch from being checked out in two local
worktrees. Git cannot prevent two machines from writing the same branch, so the
one-active-writer rule still matters.

When Codex or Claude creates the worktree, use that worktree. Ensure it is on
the stable task branch before committing. Do not create machine-specific remote
branches merely because local worktree names differ.

If Claude Code creates `.claude/worktrees/` inside the repository, add that
path to the project's `.gitignore`.

## Commits and automatic checkpoints

Treat every useful change as a possible machine switch. Do not wait for the
user to announce a handoff. After a coherent change:

1. Run the narrowest relevant checks, then broader checks when warranted.
2. Review `git diff` and `git status --short`.
3. Stage explicit, task-owned paths; avoid blanket staging in a shared tree.
4. Review `git diff --staged`.
5. Commit with a message that describes the result.
6. Push the task branch.

Prefer isolated, complete commits. A checkpoint commit is acceptable when the
work is incomplete but safe, understandable, and useful from another machine.
Label it clearly, for example:

```text
wip: checkpoint validated parser changes
```

Do not create empty reservation commits. Do not commit secrets, generated junk,
or knowingly broken work just to satisfy the checkpoint rule. If no safe
checkpoint exists, report that the latest work remains local.

## Push conflicts

If a push is rejected, assume the remote branch may contain work from another
machine:

```sh
git fetch origin --prune
git log --oneline --left-right --graph HEAD...@{upstream}
```

Inspect before reconciling. Fast-forward when possible. Rebase or merge only
when you understand both sides and repository policy allows it. Never solve a
coordination collision with a force-push.

## Pull requests

Open a pull request when the branch is ready for review or when early feedback
is genuinely needed. Do not open or update pull requests merely to signal that
an agent is alive.

The pull request should state:

- the outcome and reason;
- the important scope and explicit exclusions;
- validation performed;
- risks, rollout, or recovery notes when relevant;
- related pull requests and merge order for cross-repository work.

Keep the description optimized for a busy reviewer. Put operational detail in
commits and automated checks instead of requiring a human to reconstruct it
from a long conversation.

Before merging:

- confirm the branch is current enough for the repository's policy;
- pass required checks;
- resolve review conversations;
- review the final diff;
- squash merge unless the repository deliberately preserves branch history;
- delete the merged branch and remove obsolete local worktrees.

Remove a worktree with `git worktree remove <path>` only after confirming it is
clean and its useful commits are pushed. Never use destructive cleanup on an
unknown worktree.

## Multiple repositories

A change spanning repositories gets one branch and one pull request in each
repository. Use the same work ID and slug, link the pull requests, and document
their merge or deployment order. Do not create a parent repository that tracks
unrelated repositories' working trees unless the project deliberately uses
submodules or another explicit dependency mechanism.

## Repository-specific instructions

Add this project's install, build, test, lint, security, and release commands
to `AGENTS.md` or to a more specific `AGENTS.md` near the relevant code. Keep
those instructions concrete and executable.
