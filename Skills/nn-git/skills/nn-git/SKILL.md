---
name: nn-git
description: Reference for running the nngit CLI, covering each command's arguments and flags, the questions it asks and the flags that answer them, what it changes in git and on GitHub, and when it stops. Use when running, choosing, or troubleshooting an nngit command.
---

# nn-git

How to run `nngit`, a git helper that wraps branching, publishing, committing, and undoing in safety checks. This skill covers what each command accepts, what it does, and when it stops. It does not cover how nngit's code is designed or written.

## Before running anything

- **Install:** `brew install nikolainobadi/nn/nngit`. If `nngit` isn't on the path, stop and tell the user to install it. Don't install it yourself.
- **Version:** `nngit --version`. `nngit <command> --help` is the final word on a command's flags.
- **Where to run:** every command except `new-git`, `clear-context`, `auto-mode`, and `test-reader add`, `list` and `remove` works on the git repository that contains the current folder, and any folder inside its working tree (including a linked worktree) will do. `new-git` is the opposite: it must run in a folder that is not inside any repository. `clear-context` doesn't use git: it must run in a ShellBoss tab, from any folder. `auto-mode` and those three `test-reader` commands don't use git either, and run anywhere.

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

Without a terminal, nngit also never opens a browser and never moves the terminal to another folder; commands that would move it print `cd <path>` as the last line instead. `clear-context` is the exception: it types into the ShellBoss tab with or without a terminal.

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
- **Exit codes:** a stop exits non-zero. `check-steps` also exits 1 when it finds a problem, and `replay-steps` when a step didn't match its prediction or couldn't be checked, both after printing the whole report. Some runs exit 0 even though part of the work didn't happen, so read the output: a cancel choice (`new-branch`, `new-commit`, `new-push`, `new-pr`), a `commit only` choice or a commit message turned down in `new-push` or `new-pr`, branches that `delete-branch` skipped or couldn't delete, files `stop-tracking` or `discard --select` couldn't change, a pull request that `new-pr` opened with only the commits because its text couldn't be written, and a GitHub step that `new-git` skipped or that failed, or a push that `new-git` or `new-remote` couldn't finish.
- **Output:** every command prints plain text. None has a machine-readable format, except that `auto-mode` without an argument prints only `on` or `off`.

## Commands

Read the reference for a command group completely before running any command in it. If a reference can't be read, say so and fall back on `nngit <command> --help`.

| Group | Commands | Reference |
| --- | --- | --- |
| Branches and worktrees: create, switch, delete, and check out branches | `new-branch`, `switch-branch`, `delete-branch`, `new-worktree` | [references/branches.md](references/branches.md) |
| Repositories, remotes, and pull requests: publish work to GitHub | `new-push`, `new-remote`, `new-pr`, `new-git` | [references/publishing.md](references/publishing.md) |
| `undo` and uncommitted changes: discard, undo, untrack, commit, record a plan phase, and switch auto-mode | `discard`, `undo soft`, `undo hard`, `stop-tracking`, `new-commit`, `commit-step`, `start-phase`, `auto-mode` | [references/changes.md](references/changes.md) |
| Reports: read-only summaries of commits, a check of a plan's step commits, and a replay of their tests | `activity`, `commit-summary`, `check-steps`, `replay-steps` | [references/reports.md](references/reports.md) |
| `test-reader`: register the commands that read test files in other languages than Swift, and check what they read | `test-reader add`, `test-reader list`, `test-reader remove`, `test-reader check` | [references/test-readers.md](references/test-readers.md) |
| The terminal tab: clear a Claude Code session's context and submit a prompt | `clear-context` | [references/terminal.md](references/terminal.md) |

`references/changes.md` also describes `~/.nngit/config.json`, which `new-commit`, `new-push` and `new-pr` read, `~/.nngit/step-system.json`, which `auto-mode` reads and writes, and a repository's `.nngit/steps.json`, which `commit-step`, `check-steps`, `replay-steps`, `test-reader check` and `new-pr` read. Read the file's section before writing or changing it. `replay-steps` also keeps `~/.nngit/replay-results.json`, the steps that already matched; `references/reports.md` describes it, and it isn't edited by hand. The `test-reader` commands keep `~/.nngit/test-readers.json`, which `references/test-readers.md` describes.

Paths in this skill resolve from the directory containing this file.
