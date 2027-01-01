# Publishing commands

These commands create repositories and remotes, publish branches, and open pull requests. GitHub work goes through the `gh` CLI, which must be installed and logged in for `new-remote`, `new-pr`, and the GitHub half of `new-git`.

Contents: new-push · new-remote · new-pr · .nngit/steps.json · new-git

`new-push`, `new-remote`, and `new-pr` run from any folder inside the repository's working tree. `new-git` runs in a folder that isn't inside a repository.

Commands marked [in-progress] run the in-progress check from `SKILL.md`.

<!-- command:new-push -->
## new-push [in-progress]

```
nngit new-push [--ignore-uncommitted]
```

Publishes the current branch to a remote for the first time and sets it to track it. It fetches first, and stops when the fetch fails (see Fetching in `SKILL.md`). The remote is `origin`, or the only remote; with several remotes and none named `origin`, it asks. A branch whose upstream was deleted from the remote is published again.

| Flag | Meaning |
| --- | --- |
| `--ignore-uncommitted` | Push without the uncommitted and untracked files, and don't ask about them. |

| Question | Pass |
| --- | --- |
| Which remote to publish to (several remotes, none named `origin`) | No flag. Without a terminal this stops; rename one remote to `origin` or ask the user to run it. |
| What should happen to the uncommitted or untracked files? `ignore` (push without them), `commit` (commit everything, then push), `commit only` (commit everything, then stop), or `cancel` | `--ignore-uncommitted` for `ignore`. No flag commits: run `nngit new-commit` first. |
| Push anyway? (the branch is behind the default branch; not asked after `commit only` or `cancel`) | `--yes` |
| Commit with this message? (after choosing to commit) | `--yes` commits the first message. |

**`--yes` doesn't answer the question about uncommitted files.** Without a terminal, that question stops the run before anything changes unless you pass `--ignore-uncommitted`.

**Choosing to commit** does what `new-commit` does without `--message`: it stages everything, including untracked files, has the agent write a message, and asks about it (see `new-commit` in `changes.md`). Turning the message down and cancelling restores the staging area, and nothing is pushed.

**Changes:** makes the commit if you chose one, then runs `git push -u <remote> <branch>` unless you chose to stop. After a push with a terminal, it opens the repository's web page.

**Prints:** `Committed N files: <message>` if it made a commit, then `🚀 Pushed '<branch>' to <remote>, tracking <remote>/<branch>`, with how many commits it is ahead of the default branch. Then the files left out of the push, and how far behind the default branch it is. Without a terminal, no page is opened and no address is printed. When nothing is pushed, it exits 0 and prints one of these instead:
- after `commit only`: the `Committed` line, then `Nothing was pushed.`
- after the commit message is turned down: `Nothing was committed or pushed. Your staging area was restored.`
- after `cancel`: `Cancelled. No changes made.`

Stops when:
- the folder isn't in a repository, no branch is checked out, or the branch has no commits
- the repository has no remotes
- the fetch fails
- the branch is already published (use `git push`)
- `<remote>/<branch>` already exists but the branch doesn't track it (the message gives the `git branch --set-upstream-to` command)
- there are uncommitted or untracked files, no terminal, and no `--ignore-uncommitted`
- the branch is behind the default branch and pushing anyway isn't approved
- you choose to commit but it can't: files have conflicts, `~/.nngit/config.json` can't be read, or the guidelines file or the agent is missing. Nothing was changed
- writing the message or `git commit` fails: the staging area is restored and nothing is pushed
- the push itself fails. If it made a commit first, the commit stays, and the message says so; run `nngit new-push` again once the problem is fixed
<!-- /command:new-push -->

<!-- command:new-remote -->
## new-remote

```
nngit new-remote [--visibility public|private] [--description <text>]
```

Creates a GitHub repository named after the repository's folder (characters other than letters, digits, `.`, `-`, and `_` become `-`) under the `gh` login, adds it as `origin`, and pushes `main`. Only `main` is pushed, whatever branch is checked out.

| Flag | Meaning |
| --- | --- |
| `--visibility` | `public` or `private`. |
| `--description` | The repository's description. `""` for none. |

| Question | Pass |
| --- | --- |
| Description | `--description`. Without a terminal it is left empty. |
| Who should be able to see the repository? | `--visibility public\|private` |
| Create this GitHub repository? | `--yes` |

**Changes:** creates the GitHub repository, adds `origin`, and runs `git push -u origin main`.

**Prints:** `Created <owner/repo> and added it as origin.`, then `Pushed main and set it to track origin/main.` or `Push failed: <detail>` with `Run git push -u origin main to try again.`, then `🔗 <url>`. A failed push still exits 0, with the repository and `origin` in place.

Stops when:
- the folder isn't in a repository (run `git init` or `nngit new-git` first)
- the repository already has an `origin` remote
- there is no local `main` branch
- the folder name can't be a GitHub repository name
- `gh` isn't installed or logged in, its login can't be read, or GitHub can't be checked
- the repository already exists on GitHub
- creating the repository fails: it may exist on GitHub by then. The message says to check, then either `git remote add origin <url>` and `nngit new-push`, or run `nngit new-remote` again.
<!-- /command:new-remote -->

<!-- command:new-pr -->
## new-pr [in-progress]

```
nngit new-pr [--base <branch> | --base-pr <number>] [--skip-summary] [--ignore-uncommitted]
```

Opens a pull request for the current branch, publishing it first if it isn't on the remote yet and pushing new commits first when you approve. It fetches first, and stops when the fetch fails (see Fetching in `SKILL.md`). An agent writes the title and a short summary, and the commits are listed below the summary (see **The written text**). The remote is the branch's upstream remote, else `origin`, else the only remote. Uncommitted files are included only when you choose to commit them.

| Flag | Meaning |
| --- | --- |
| `--base` | The branch to merge into. Defaults to the default branch. |
| `--base-pr` | An open pull request number to stack on; its branch becomes the base. |
| `--skip-summary` | Open the pull request with only the commits, without having an agent write a title and summary (see **Skipping the text**). |
| `--ignore-uncommitted` | Leave out the uncommitted and untracked files, and don't ask about them. |

| Question | Pass |
| --- | --- |
| What should happen to the uncommitted or untracked files? `ignore` (open the pull request without them), `commit` (commit everything, then open it), `commit only` (commit everything, then stop), or `cancel` | `--ignore-uncommitted` for `ignore`. No flag commits: run `nngit new-commit` first. |
| Commit with this message? (after choosing to commit) | `--yes` commits the first message. |
| Push N commits and open the pull request? | `--yes`. Not asked after the question about uncommitted files, because continuing there approves the push. |
| Open the pull request with this text? | `--yes` uses the first text. `--skip-summary` has none written, so nothing is asked. |
| Write another text, or cancel? (after declining the text) | No flag |
| The branch already has an open pull request: push, commit and push, commit only, open, or cancel (see **An existing pull request**) | No flag. Without a terminal this always stops, and the message includes the pull request's address. |
| Push to the existing pull request? (after choosing open) | No flag |

**Uncommitted files:** `--yes` doesn't answer the question about them. Without a terminal, it stops the run before anything changes unless you pass `--ignore-uncommitted`. When the branch has no commits the base doesn't already have, `ignore` isn't offered, and `--ignore-uncommitted` stops the run because there is nothing to open a pull request with: commit the files first. Choosing to commit does what `new-commit` does without `--message`: it stages everything, including untracked files, has the agent write a message, and asks about it (see `new-commit` in `changes.md`). Turning the message down and cancelling restores the staging area, and nothing is pushed.

**Without a terminal, pass `--yes` or `--skip-summary`,** even for a branch that isn't on the remote yet or has nothing to push. Publishing asks no question of its own, but the text does. Without either flag, the run stops before pushing with `No selection made for "What should happen instead of opening the pull request with this text?". Pass --yes.` `--skip-summary` alone isn't enough when the branch is already on the remote and has new commits to push: that question still needs `--yes`. With `--yes` and no terminal, the text isn't printed, so read the pull request afterwards to see what it says.

**An existing pull request:** no text is written, so `--skip-summary` has no effect, and `--base` and `--base-pr` are ignored. The question about uncommitted files isn't asked on its own; its commit choices join the existing question:
- `push` is offered only when there are commits that can be pushed. It leaves uncommitted files out.
- `commit` (commit everything, then push) and `commit only` (commit everything, then stop) are offered when there are uncommitted or untracked files, even with nothing to push yet. They aren't offered when the branch is behind or has diverged from its remote copy, or with `--ignore-uncommitted`.
- `open` and `cancel` are always offered.

**The written text:**
- **The agent** is the command `new-commit` uses, `codex exec` by default.
- **It reads** the subjects of the branch's commits (merge commits left out), the list of changed files with how many lines changed in each, and the diff against the base. The diff leaves out tests, lock files, and files `.gitattributes` marks `linguist-generated`. A file that a path rule in the repository's `.nngit/steps.json` matches is a test only when the rule says so (see below). A diff still over 400,000 bytes isn't sent, only the commits and the file list.
- **It writes** a title and a summary. It's asked for a title under 70 characters, and a summary of at most 6 bullets and 150 words. No flag changes that.
- **nngit adds** the commit subjects below the summary, folded under a line such as `3 commits`.
- **Before anything is pushed,** it shows the text and asks. Declining offers another text, written to differ from the ones turned down, or cancel.

**Skipping the text:** with `--skip-summary`, no agent runs, nothing is asked about a text, and no warning is printed. The title and body are the ones `gh` fills in from the commits. A missing agent or a `~/.nngit/config.json` that can't be read doesn't matter and isn't reported. It works with `--base`, `--base-pr`, and `--yes`.

**When the agent can't write,** the pull request still opens, with the title and body `gh` fills in from the commits. Nothing is asked about the text, with or without `--yes`. This happens when the agent isn't installed, `~/.nngit/config.json` can't be read, or the first try fails.

**Changes:** makes the commit if you chose one, publishes (`git push -u`) or pushes the branch when needed, creates the pull request with `gh`, then opens it in the browser when there's a terminal.

**Prints:** `Committed N files: <message>` if it made a commit, then `🔀 Opened pull request: <url>` and `<head> → <base>`, then whether it published or pushed first, a warning about the text if there is one, and how many uncommitted files were left out. The address is printed even when no browser opens. These endings also exit 0:
- after `cancel`, for the uncommitted files, the text, or an existing pull request: `Cancelled. No changes made.`
- after cancelling the text once a commit was made: the `Committed` line, then `Cancelled. The commit stays, and nothing was pushed.`
- after `commit only`: the `Committed` line, then `Nothing was pushed.`
- after the commit message is turned down: `Nothing was committed or pushed. Your staging area was restored.`

The warnings about the text, all with exit code 0:
- `The diff was too big to send, so the summary was written from the commits and file list.`
- `Opened with only the commits: '<executable>' isn't installed.`
- `Opened with only the commits: ~/.nngit/config.json can't be read (<detail>).`
- `Opened with only the commits: writing the summary failed (<detail>).`

`--base` and `--base-pr` can't be passed together.

Stops when:
- the folder isn't in a repository, no branch is checked out, or the branch has no commits
- the repository has no remotes, or there are several, none is `origin`, and the branch tracks none (publish it with `nngit new-push` first)
- the fetch fails
- `gh` isn't installed or logged in, or GitHub can't be read
- the remote isn't hosted on GitHub
- the `--base-pr` pull request isn't open, or comes from a fork
- no `--base` was given and nngit can't tell which branch is the default
- the base is the current branch, or isn't on the remote
- the branch is behind or has diverged from its remote copy (pull, rebase, or merge first)
- the branch has no commits the base doesn't already have, and there are no uncommitted files or `--ignore-uncommitted` was passed
- there are uncommitted or untracked files, no terminal, and no `--ignore-uncommitted`
- you choose to commit but it can't: files have conflicts, `~/.nngit/config.json` can't be read, or the guidelines file or the agent is missing. Nothing was changed
- writing the commit message or `git commit` fails: the staging area is restored and nothing is pushed
- the push question is declined
- the question about the text goes unanswered without a terminal
- another text is asked for and the agent fails to write it: `Couldn't write another text (<detail>).` Nothing was pushed
- push is chosen for an existing pull request with nothing to push
- creating the pull request fails after the push: the push stays, and running `nngit new-pr` again opens the pull request without pushing again
- anything fails after it made a commit: the commit stays, the message says what failed, and running `nngit new-pr` again is safe
<!-- /command:new-pr -->

## .nngit/steps.json

`new-pr` reads this file from the root of the repository, not the home folder. It's optional. Its path rules decide which files count as tests, and tests are left out of the diff the agent summarizes. When the file can't be read, isn't valid JSON, or has a rule without a `glob` or a known `kind`, all its rules are skipped without a message, and the command carries on.

```json
{
  "paths": [
    { "glob": "functions/checks/**", "kind": "test" },
    { "glob": "Sources/*Testing/**", "kind": "test" },
    { "glob": "spec/**", "kind": "docs" }
  ]
}
```

| Key | Shape | Effect |
| --- | --- | --- |
| `paths` | array of `{ "glob", "kind" }` | Rules checked in order. The first rule whose glob matches a file sets its kind. Optional. |
| `paths[].glob` | string | A path from the repository root. `*` matches any part of one folder or file name, `**` matches any number of folders (including none), and anything else matches literally. The glob must match the whole path. |
| `paths[].kind` | `production`, `test`, `flow`, `docs`, `build`, or `config` | `test` leaves the file out of the diff. Every other kind means it isn't a test. |

Other keys are ignored. Lock files and files marked `linguist-generated` are left out whatever a rule says.

**Without a matching rule,** a file is a test when it's in a folder whose name ends in `Tests`, in a `test`, `tests`, `__tests__` or `spec` folder, or when its name contains `.test.` or `.spec.`. A `Tests` folder doesn't make a test of `Package.swift`, a file inside a `*.xcodeproj` folder, or an `.md` file inside a `Flows` folder.

<!-- command:new-git -->
## new-git

```
nngit new-git [--gitignore keep|replace|append | --no-gitignore] [--remote | --no-remote] [--visibility public|private] [--description <text>]
```

Creates a git repository in the current folder on `main`, with a `.gitignore` and an initial commit of everything in the folder, and optionally a GitHub repository like `new-remote` makes. The `.gitignore` template is `~/.nngit/templates/gitignore` when that file exists, otherwise a built-in one. Git's `user.name` and `user.email` must be set.

| Flag | Meaning |
| --- | --- |
| `--gitignore` | What to do with an existing `.gitignore`: `keep` it, `replace` it with the template, or `append` the template lines it's missing. Ignored when there's no `.gitignore`. |
| `--no-gitignore` | Write no `.gitignore` and ask nothing about it. |
| `--remote` | Also create a GitHub repository. Stops if that isn't possible. |
| `--no-remote` | Don't create a GitHub repository. |
| `--visibility`, `--description` | As in `new-remote`. |

| Question | Pass |
| --- | --- |
| What should happen to the existing `.gitignore`? | `--gitignore keep\|replace\|append` or `--no-gitignore` |
| Create a GitHub repository too? | `--remote` or `--no-remote` |
| Description | `--description`. Without a terminal it is left empty. |
| Who should be able to see the repository? | `--visibility public\|private` |
| Create this GitHub repository? | `--yes` |

Without `--remote` or `--no-remote`, when `gh` can't be used, the GitHub part is skipped without asking, and `--visibility` and `--description` are ignored.

**Creates:** the repository on `main`, the `.gitignore`, and a commit `Initial commit` of every file. With a GitHub repository: creates it, adds `origin`, and runs `git push -u origin main`.

**Prints:** `Created a git repository in <path> on main with an initial commit.`, a line saying what happened to the `.gitignore`, and for GitHub the same lines as `new-remote`. When the GitHub part is skipped or creating the repository fails, it says why and ends with `Run nngit new-remote once that's fixed`; the local repository stays and the run exits 0.

`--remote` and `--no-remote` can't be passed together, nor `--gitignore` with `--no-gitignore`, nor `--visibility` or `--description` with `--no-remote`.

Stops when:
- the folder is already inside a repository (use `nngit new-remote` for a GitHub repository)
- git's `user.name` or `user.email` isn't set
- with `--remote`: the folder name can't be a GitHub repository name, `gh` isn't installed or logged in, its login or GitHub can't be read, or the repository already exists on GitHub
- the GitHub repository is declined
- a local step fails after `git init`: the message says what was done and gives the commands that finish the setup by hand
<!-- /command:new-git -->
