# Parallel Agent Workflow

A small GitHub template for solo builders using Codex and Claude across
multiple machines and parallel tasks.

It gives agents enough structure to coordinate through Git without making you
approve every checkpoint, write handoff messages, or maintain a separate task
database.

[Use this template](https://github.com/new?template_owner=pepuscz&template_name=parallel-agent-workflow)

## The whole idea

For each task, use:

> one stable shared branch + a dedicated worktree + one active writer at a time

Different tasks can run in parallel. The same task can have a local worktree on
more than one machine, but only one machine or agent writes to its branch at a
time.

The remote branch is the coordination record. Local chat history, uncommitted
files, stashes, and worktree folders are not. Session portability varies by
tool and mode, so another agent must be able to reconstruct the work from Git.

## Start a task

Use a short, machine-neutral branch name. Include an issue number or another
stable work ID when you have one:

```text
feat/123-wake-router
fix/20260812-login-timeout
docs/42-install-guide
```

Do not put a machine name, agent name, or session ID in the branch name.

If your app creates the worktree, keep it and create the stable task branch
before the first commit. Codex managed worktrees start on a detached `HEAD`;
use **Create branch here** in the app. Claude Desktop creates a worktree for
each session. Claude Code can do the same with `claude --worktree <name>`.

To create a worktree yourself:

```sh
git fetch origin --prune
git worktree add -b feat/123-wake-router ../my-project-wake-router origin/HEAD
git -C ../my-project-wake-router push -u origin HEAD
```

The local folder name is disposable and may differ on every machine. The
branch name must stay the same.

## Work without babysitting

Every modifying agent session should follow the same loop:

1. Fetch and inspect the branch, upstream, worktrees, and local changes.
2. Make one bounded change.
3. Run the relevant checks.
4. Stage only files owned by the task and review the staged diff.
5. Make a coherent commit and push it.

This happens after useful changes, not only when someone announces a handoff.
If work is incomplete, a clearly labelled checkpoint commit is fine when it is
safe and understandable. Do not commit secrets or knowingly broken code merely
to create a checkpoint.

When returning to a clean worktree, synchronize with:

```sh
git fetch origin --prune
git pull --ff-only
```

If the worktree is dirty or the push is rejected, stop and inspect. Do not
force-push over work from another machine.

## Continue on another machine

On a machine where the branch does not yet exist locally:

```sh
git fetch origin --prune
git worktree add --track -b feat/123-wake-router \
  ../my-project-wake-router origin/feat/123-wake-router
```

Then open that worktree in Codex or Claude. The new session should reconstruct
the task from the branch, commits, tests, and—once it exists—the pull request.
No special user-authored handoff message is required.

Git cannot coordinate changes that have not reached GitHub. A sudden power or
network failure can still lose local, uncommitted work; frequent coherent
pushes keep that window small without adding another system.

## Open a pull request when it helps the human

A pushed branch is the machine-to-machine checkpoint. A pull request is for
review and merging; it is not a lock or a heartbeat.

Open the pull request when the change is reviewable. Use a draft pull request
only when early human feedback is genuinely useful. Keep its description
short: outcome, scope, validation, risks, and related work. Prefer squash merge
so useful checkpoint commits do not clutter the default branch.

## Sensible GitHub enforcement for a solo repository

Instructions guide agents; a repository ruleset protects the default branch.
A practical solo baseline is:

- require a pull request before merging, with zero required approvals;
- require review conversations to be resolved;
- require linear history;
- block force-pushes and deletion of the default branch;
- allow squash merge and delete merged branches automatically;
- require project-specific status checks when reliable CI exists.

Zero required approvals is deliberate: a solo owner cannot approve their own
pull request. The pull request still creates a reviewable merge boundary without
deadlocking the repository.

Repository rulesets are available for public repositories on GitHub Free.
Private-repository availability depends on the GitHub plan. A repository made
from this template receives the files, not this template repository's settings,
so configure its ruleset separately under **Settings → Rules → Rulesets**.

## If you later add a GitHub organization or team

Keep the same workflow. GitHub Team and Enterprise organizations can apply one
organization-level ruleset to many repositories, reducing repeated settings.
A public organization `.github` repository can also provide default community
health files such as `CONTRIBUTING.md`.

Still keep small `AGENTS.md` and `CLAUDE.md` entry points in each repository.
Organization defaults are useful on GitHub, but local agents need instructions
available in the clone, and each project still needs its own build and test
commands.

For changes spanning repositories, use the same work ID and slug but create one
branch and pull request per repository. Link the pull requests and state their
merge order.

## Files in this template

- `CONTRIBUTING.md` is the canonical workflow.
- `AGENTS.md` points Codex and compatible agents to it.
- `CLAUDE.md` imports the same instructions for Claude Code.
- `.github/pull_request_template.md` keeps review requests concise.

The template intentionally contains no application scaffold, CI workflow,
dependency files, or bulk Git automation. Add only what your project needs.

## Sources

This workflow was checked against the current primary documentation:

- [GitHub Flow](https://docs.github.com/en/get-started/using-github/github-flow)
- [Git worktrees](https://git-scm.com/docs/git-worktree.html)
- [Codex worktrees](https://learn.chatgpt.com/docs/environments/git-worktrees)
- [Claude Code worktrees](https://code.claude.com/docs/en/worktrees)
- [GitHub repository rulesets](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets)
- [GitHub organization rulesets](https://docs.github.com/en/organizations/managing-organization-settings/creating-rulesets-for-repositories-in-your-organization)
- [GitHub template repositories](https://docs.github.com/en/repositories/creating-and-managing-repositories/creating-a-template-repository)

## License

[MIT](LICENSE)
