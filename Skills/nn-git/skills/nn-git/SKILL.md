---
name: nn-git
description: Reference for running the nngit CLI, covering each command's flags, the questions it asks, what it changes in git and on GitHub, and when it stops. Use when running, choosing, or troubleshooting an nngit command, or when the user asks what they got done or merged today, yesterday, or in recent days.
---

# nn-git

How to run `nngit`, a git helper that wraps branching, publishing, committing, and undoing in safety checks. This skill covers what each command accepts, what it does, and when it stops. It does not cover how nngit's code is designed or written.

## Before running anything

- **Install:** `brew install nikolainobadi/nn/nngit`. If `nngit` isn't on the path, stop and tell the user to install it. Don't install it yourself.
- **Version:** `nngit --version`. `nngit <command> --help` is the final word on a command's flags.
- **Where to run:** every command except `new-git` and `recap` works on the git repository that contains the current folder, and any folder inside its working tree (including a linked worktree) will do. `new-git` is the opposite: it must run in a folder that is not inside any repository. `recap` runs from any folder, inside a repository or not, because it reads from GitHub.

## Flags every command shares

| Flag | Effect |
| --- | --- |
| `--non-interactive` | Never prompt. A question no flag answered stops the command. |
| `--yes` | Approves every yes/no confirmation. It does not pick from a list or type a value, and it doesn't turn prompting off on its own. |
| `NO_PROMPT` | Environment variable. Any non-empty value acts like `--non-interactive`. |

Both flags work before or after the subcommand (`nngit --yes new-push` or `nngit new-push --yes`).

**Update prompt:** when a Homebrew-installed nngit runs in a terminal and a new minor or major version is known (a patch release alone is never offered), a command that succeeds may end with `Version <new> of nngit is available` and the question `Update now?`. Approving runs `brew update && brew upgrade nikolainobadi/nn/nngit`. With `--yes`, it prints that command instead of asking or updating. Non-interactive runs, including every run from an agent's shell, never check or ask.

**An agent's shell has no terminal, so every run is non-interactive** even without `--non-interactive`. Pass every value a command would ask for. A question left unanswered stops the command before it changes anything, with one of these messages:

- `Missing required value for "<question>". Pass <flag>.`
- `No selection made for "<question>". Pass <flag>.`
- `Confirmation required for "<question>". Pass --yes.`

Some questions have no flag, so they always stop a run without a terminal: picking from a list after `--select` (`discard`, `stop-tracking`, `undo`), the remote choice in `new-push`, and the existing-pull-request choice in `new-pr`. Each command's block names these.

**Uncommitted files stop `new-push` and `new-pr` without a terminal,** even with `--yes`, because `--yes` doesn't decide what happens to them. Uncommitted here includes untracked files. Check `git status --short` first, then either:
- commit them with `nngit new-commit --message "<text>"` when they belong in the push or pull request. It commits everything, so ask the user when some of the files aren't part of the work.
- pass `--ignore-uncommitted` to leave them out, and tell the user which files were left out.

`--ignore-uncommitted` doesn't answer the existing-pull-request choice in `new-pr`.

Without a terminal, nngit also never opens a browser and never moves the terminal to another folder; commands that would move it print `cd <path>` as the last line instead.

## Commands marked [in-progress]

`discard`, `new-branch`, `new-pr`, `new-push`, `stop-tracking`, `switch-branch`, `undo soft`, and `undo hard` stop before changing anything when a merge, rebase, cherry-pick, revert, or bisect is in progress: `A <operation> is in progress. Finish it or abort it, then run nngit <command> again.` No flag skips this. Tell the user rather than aborting their operation yourself.

## Fetching

These commands fetch every remote, with pruning, before deciding anything. A repository with no remotes skips the fetch.

| Command | If the fetch fails |
| --- | --- |
| `new-branch`, `delete-branch`, `new-worktree` | Carries on with local refs and prints a notice |
| `switch-branch` | Fetches only with `--fetch`; a failure prints a notice |
| `new-push`, `new-pr` | Stops: `Couldn't fetch from the remote (<detail>)` |

## After a command runs

- **Follow-ups:** read the last lines of the output. They name what to run next, such as a `cd <path>` line, a `Restore with: git branch ...` line, or a `To redo: git reset ...` line.
- **Failures:** most stops change nothing; each command's **Stops when** list says when a stop comes after something was already changed, and what is left behind.
- **Exit codes:** a stop exits non-zero. Some runs exit 0 even though part of the work didn't happen, so read the output: a cancel choice (`new-branch`, `new-commit`, `new-push`, `new-pr`), a `commit only` choice or a commit message turned down in `new-push` or `new-pr`, branches that `delete-branch` skipped or couldn't delete, files `stop-tracking` or `discard --select` couldn't change, a pull request that `new-pr` opened with only the commits because its text couldn't be written, a summary that `recap --summary` couldn't write, and a GitHub step that `new-git` skipped or that failed, or a push that `new-git` or `new-remote` couldn't finish.
- **Output:** every command prints plain text. None has a machine-readable format.

## Commands

Read the reference for a command group completely before running any command in it. If a reference can't be read, say so and fall back on `nngit <command> --help`.

| Group | Commands | Reference |
| --- | --- | --- |
| Branches and worktrees: create, switch, delete, and check out branches | `new-branch`, `switch-branch`, `delete-branch`, `new-worktree` | [references/branches.md](references/branches.md) |
| Repositories, remotes, and pull requests: publish work to GitHub | `new-push`, `new-remote`, `new-pr`, `new-git` | [references/publishing.md](references/publishing.md) |
| `undo` and uncommitted changes: discard, undo, untrack, and commit | `discard`, `undo soft`, `undo hard`, `stop-tracking`, `new-commit` | [references/changes.md](references/changes.md) |
| Reports: read-only summaries of a repository's commits, and of the pull requests the user merged across all their repositories | `activity`, `commit-summary`, `recap` | [references/reports.md](references/reports.md) |

`references/changes.md` also describes `~/.nngit/config.json`, which `new-commit`, `new-push`, `new-pr` and `recap --summary` read, and `references/publishing.md` describes a repository's `.nngit/steps.json`, which `new-pr` reads. Read the file's section before writing or changing it.

Paths in this skill resolve from the directory containing this file.
