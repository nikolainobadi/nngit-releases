# nngit

Simpler Git commands with safety checks, AI commit messages, and repo activity

nngit is a macOS command-line tool for everyday Git work: creating and switching branches, working with worktrees, publishing branches, opening pull requests, and cleaning up finished work. Interactive prompts help you choose targets and review actions.

This repository holds release builds only. Source code is not hosted here.

## Install

Requires macOS 15 or later, Homebrew, and Git.

```sh
brew install nikolainobadi/nn/nngit
```

When you run a Homebrew-installed copy interactively in a terminal, nngit checks for updates in the background. After a successful command, it may offer to install a newer minor or major release. Accepting runs `brew update && brew upgrade nikolainobadi/nn/nngit`. With `--yes`, nngit prints the upgrade command for you to run manually. Non-interactive runs skip update checks, and patch releases alone do not trigger notices.

GitHub workflows also require the GitHub CLI (`gh`), authenticated to your account. AI commit messages require a configured message generator; the default is Codex CLI (`codex exec`). You can supply your own commit message without an AI generator.

## Get started

From an existing Git repository, view your activity over the last seven calendar days:

```sh
nngit activity --days 7 --verbose
```

This shows a day-by-day breakdown of your commits and change activity, including days with no commits. Add `--everyone` to include all authors. Activity scores measure the size of changes, not their difficulty or quality.

Sign in with `gh auth login` to see pull requests you opened that were merged over the last seven calendar days. You can run the recap from any directory.

```sh
nngit recap --days 7
```

The recap includes today and groups pull requests by GitHub repository with file and line totals. Run `nngit recap` for today or use `--yesterday` for yesterday only. Add `--summary` to get a summary from the same agent used by `new-commit`. If the agent is unavailable or fails, the recap still prints the pull requests and totals.

Explore the available commands and their options:

```sh
nngit --help
nngit new-branch --help
```

## Commands

Run repository commands from the repository you want to work in.

| Command | What it does |
| --- | --- |
| `nngit new-git` | Initialize the current folder with a `.gitignore` and an initial commit, with optional GitHub repository creation. |
| `nngit new-branch` | Create a branch from the current one after checking whether it is safe to branch from. When name normalization changes your input, the report shows both the requested name and the name used. |
| `nngit switch-branch` | Choose a local or remote branch, or find the worktree where it is already checked out. |
| `nngit new-worktree` | Create a worktree for a new or existing branch under `.worktrees/`. |
| `nngit new-commit` | Stage every change and generate a commit message for review. |
| `nngit new-push` | Publish the current branch to a remote for the first time and set up tracking, with an option to commit local changes first. |
| `nngit new-pr` | Draft a pull request title and summary for review, then open the pull request, publishing or pushing the branch first when needed. You can also commit local changes in the same run. |
| `nngit new-remote` | Create a GitHub repository, add it as `origin`, and push `main`. |
| `nngit delete-branch` | Delete finished local branches, with confirmation for removing associated worktrees. |
| `nngit stop-tracking` | Stop tracking files matched by `.gitignore`, keeping them on disk. |
| `nngit discard` | Discard uncommitted changes, with options to choose files and staged or unstaged changes. |
| `nngit undo soft` | Undo commits while keeping their changes staged. |
| `nngit undo hard` | Undo commits and throw away their changes. |
| `nngit activity` | Summarize repository activity for today or a chosen number of days. |
| `nngit commit-summary` | List commits on the current branch with file and line change counts and totals. Use `--base <ref>` to compare against a specific branch, tag, or commit; otherwise it uses the repository's default branch, preferring its remote reference. An explicit base is required on the default branch or when it cannot be determined. In an interactive terminal, highlight a commit to see its full message and per-file changes. Press Enter or `q` to close the browser and print the list, or pass `--non-interactive` to print it directly. |
| `nngit recap` | List your merged GitHub pull requests across repositories, with an optional AI summary. |

`discard` and `undo hard` remove changes. Review each command's help before using them. Undo commands block pushed commits and commits authored by others unless you explicitly pass `--force`; `undo hard` also blocks uncommitted tracked changes and file collisions.

## Commit messages

`new-commit` stages **every change**, including untracked files that Git does not ignore. Review your working tree before running it.

With the default generator installed and ready to use:

```sh
nngit new-commit
```

nngit passes the staged diff and your commit guidelines to the configured generator, then shows the proposed message for confirmation. You can accept it, request another message, or cancel. Cancellation or a failure after staging attempts to restore the previous staging state. If restoration fails, nngit tells you to check `git status` before committing. Any default configuration files created remain in place.

The first run creates `~/.nngit/config.json` and starter guidelines at `~/.nngit/guidelines/commit-message.md`. Edit the guidelines to control message style, or change `commitMessage.generator` in the config to use another executable and argument list.

To skip generation and provide your own message instead:

```sh
nngit new-commit --message "Fix branch selection"
```

This also stages every change before committing.

## Publishing branches and pull requests

When you have uncommitted or untracked files, `new-push` and `new-pr` prompt you to choose what to do. You can commit everything with the same message generator as `new-commit`, then continue publishing or stop after the commit. Cancelling at commit-message approval restores your previous staging state when possible. In scripts, commit first or pass `--ignore-uncommitted` to leave local changes out. Use `--yes` when the push itself needs approval.

For a new pull request, `new-pr` uses the agent configured for `new-commit` to draft a title and summary from the branch's commits, changed files, and filtered diff. You can review the draft, ask for another, or cancel before pushing. The pull request body lists the commit subjects below the summary. In scripts, use `--yes` to accept the first draft when available. Use `--skip-summary` to let GitHub CLI fill in the title and body from the commits, as it also does when the agent is unavailable or the initial draft fails. If you use `paths` rules in the repository’s `.nngit/steps.json` to identify tests, keep them. `new-pr` uses them to exclude test files from the diff it sends to the agent.

## Claude Code integration

The `nn-git` plugin provides a reference skill for nngit's commands, flags, prompts, and safety checks. With the `nn-skills-marketplace` marketplace configured in Claude Code, install it with:

```sh
claude plugin install nn-git@nn-skills-marketplace
```

Use `/nn-git:new-branch [name or description]` to create a branch through nngit. With no argument, the shortcut derives a name from the work under discussion, asking for one if there is no context. If the default branch has unpushed commits, it asks whether to move them onto the new branch, push them first, or cancel.

## Releases

Builds and release notes for every version are on the [releases page](https://github.com/nikolainobadi/nngit-releases/releases).