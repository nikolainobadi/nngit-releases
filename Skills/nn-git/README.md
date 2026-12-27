# nn-git

A Claude Code skill that teaches an agent how to run [nngit](https://github.com/nikolainobadi/nngit-releases), a git helper that wraps branching, publishing, committing, and undoing in safety checks. It covers each command's arguments and flags, the questions it asks and the flags that answer them, what it changes, and when it stops. It doesn't cover how nngit's code is designed or written.

## Installation

The skill ships as a plugin in the `nn-skills-marketplace` marketplace:

    claude plugin install nn-git@nn-skills-marketplace

## Invoking it

The skill activates on its own for requests that run or ask about an nngit command. Examples:

- "Open a PR for this branch against develop" → reads `references/publishing.md` and runs `nngit new-pr --base develop --yes`.
- "Clean up my merged branches" → reads `references/branches.md` and runs `nngit delete-branch --all-merged --yes`.
- "Undo my last two commits but keep the changes" → reads `references/changes.md` and runs `nngit undo soft 2 --yes`.

## Shortcuts

`/nn-git:new-branch [name or description]` creates a branch with `nngit new-branch` instead of plain git. It has `disable-model-invocation: true`, so it runs only when you type it and its description takes no space in Claude's context. With no argument it derives a kebab-case name from the work under discussion.

## Files

| File | Role |
| --- | --- |
| `skills/nn-git/SKILL.md` | Installing, where to run, the shared flags, running without a terminal, the in-progress check, fetching, and the command index |
| `skills/nn-git/references/branches.md` | `new-branch`, `switch-branch`, `delete-branch`, `new-worktree` |
| `skills/nn-git/references/publishing.md` | `new-push`, `new-remote`, `new-pr`, `new-git` |
| `skills/nn-git/references/changes.md` | `discard`, `undo soft`, `undo hard`, `stop-tracking`, `new-commit`, `commit-step`, `start-phase`, `auto-mode`, `~/.nngit/config.json`, `~/.nngit/step-system.json`, and `.nngit/steps.json` |
| `skills/nn-git/references/reports.md` | `activity`, `commit-summary`, `check-steps`, `replay-steps` |
| `skills/nn-git/references/test-readers.md` | `test-reader add`, `test-reader list`, `test-reader remove`, `test-reader check`, and `~/.nngit/test-readers.json` |
| `skills/nn-git/references/terminal.md` | `clear-context` |
| `skills/new-branch/SKILL.md` | `/nn-git:new-branch` shortcut: creates a branch with `nngit new-branch` (only you can invoke it) |
| `skills/nn-git/manifest.json` | Baseline for incremental updates (data; do not edit by hand) |

## Requirements

- **nngit:** `brew install nikolainobadi/nn/nngit`. The skill tells the agent to stop when it's missing.
- **nnci:** `brew install nikolainobadi/nn/nnci`, for `commit-step` and `replay-steps`. The repository also needs its test jobs in a committed `.nnci/nnci.json`; the nnci skill describes that file.
- **A test reader:** only for checking tests in other languages than Swift. `test-readers/mocha` in the GitHappens repository has one for Mocha.
- **gh:** installed and logged in, for `new-remote`, `new-pr`, and the GitHub part of `new-git`.
- **An agent command:** `codex` by default, or the one set in `~/.nngit/config.json`. `new-commit` needs it unless you pass `--message`, and so does choosing to commit from `new-push` or `new-pr`. `new-pr` also uses it to write the title and summary, and opens the pull request with only the commits when it's missing.

## Maintenance

The source lives at `nngit/Skills/nn-git` in the GitHappens repository. The source for each command's behavior is its flow file in `nngit/Flows/` and its feature folder in `nngit/Sources/nngit/Features/`. A change to a command's flags, the config file format, or output updates this skill in the same change: ask nn-skill-gen to update the CLI reference skill from the `nngit` folder. It re-reads only the commands whose sources changed and rewrites only their `<!-- command:… -->` sections.
