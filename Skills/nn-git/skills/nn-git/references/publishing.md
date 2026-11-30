# Publishing commands

These commands create repositories and remotes, publish branches, and open pull requests. GitHub work goes through the `gh` CLI, which must be installed and logged in for `new-remote`, `new-pr`, and the GitHub half of `new-git`.

Contents: new-push · new-remote · new-pr · new-git

`new-push`, `new-remote`, and `new-pr` run from any folder inside the repository's working tree. `new-git` runs in a folder that isn't inside a repository.

Commands marked [in-progress] run the in-progress check from `SKILL.md`.

<!-- command:new-push -->
## new-push [in-progress]

```
nngit new-push
```

Publishes the current branch to a remote for the first time and sets it to track it. It fetches first, and stops when the fetch fails (see Fetching in `SKILL.md`). The remote is `origin`, or the only remote; with several remotes and none named `origin`, it asks. A branch whose upstream was deleted from the remote is published again.

| Question | Pass |
| --- | --- |
| Which remote to publish to (several remotes, none named `origin`) | No flag. Without a terminal this stops; rename one remote to `origin` or ask the user to run it. |
| Push anyway? (uncommitted or untracked files, or the branch is behind the default branch) | `--yes` |

**Changes:** `git push -u <remote> <branch>`. Then, with a terminal, it opens the repository's web page.

**Prints:** `🚀 Pushed '<branch>' to <remote>, tracking <remote>/<branch>`, with how many commits it is ahead of the default branch. Then the files left out of the push, and how far behind the default branch it is. Without a terminal, no page is opened and no address is printed.

Stops when:
- the folder isn't in a repository, no branch is checked out, or the branch has no commits
- the repository has no remotes
- the fetch fails
- the branch is already published (use `git push`)
- `<remote>/<branch>` already exists but the branch doesn't track it (the message gives the `git branch --set-upstream-to` command)
- the push itself fails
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
nngit new-pr [--base <branch> | --base-pr <number>]
```

Opens a pull request for the current branch, publishing it first if it isn't on the remote yet and pushing new commits first when you approve. It fetches first, and stops when the fetch fails (see Fetching in `SKILL.md`). The title and body come from the branch's commits. The remote is the branch's upstream remote, else `origin`, else the only remote. Uncommitted files are never included.

| Flag | Meaning |
| --- | --- |
| `--base` | The branch to merge into. Defaults to the default branch. |
| `--base-pr` | An open pull request number to stack on; its branch becomes the base. |

| Question | Pass |
| --- | --- |
| Push N commits and open the pull request? | `--yes` |
| The branch already has an open pull request: push, open, or cancel | No flag. Without a terminal this always stops, and the message includes the pull request's address. |
| Push to the existing pull request? (after choosing open) | No flag |

A branch that isn't on the remote yet is published without asking. When the branch already has an open pull request, `--base` and `--base-pr` are ignored.

**Changes:** publishes (`git push -u`) or pushes the branch when needed, creates the pull request with `gh`, then opens it in the browser when there's a terminal.

**Prints:** `🔀 Opened pull request: <url>` and `<head> → <base>`, then whether it published or pushed first and which uncommitted files were left out. The address is printed even when no browser opens. Choosing cancel prints `Cancelled. No changes made.` and exits 0.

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
- the branch has no commits the base doesn't already have
- the push question is declined
- push is chosen for an existing pull request with nothing to push
- creating the pull request fails after the push: the push stays, and running `nngit new-pr` again opens the pull request without pushing again
<!-- /command:new-pr -->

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
