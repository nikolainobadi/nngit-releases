# Branch and worktree commands

These commands create, switch to, delete, and check out local branches. "The default branch" is the one the remote's HEAD names, falling back to git's `init.defaultBranch` setting. A worktree is a second working folder for the same repository; nngit puts new ones in `.worktrees/` inside the main folder.

Contents: new-branch · switch-branch · delete-branch · new-worktree

Run every command in this file from any folder inside the repository's working tree, including a linked worktree.

Commands marked [in-progress] run the in-progress check from `SKILL.md`.

<!-- command:new-branch -->
## new-branch [in-progress]

```
nngit new-branch [<name>] [--unpushed move|push|cancel]
```

Creates a branch from the current one and switches to it, carrying uncommitted changes along. It fetches first (see Fetching in `SKILL.md`), and fast-forwards the current branch when it's behind its upstream. The repository needs at least one commit.

| Flag | Meaning |
| --- | --- |
| `<name>` | The new branch's name. It is lowercased, and each run of spaces or underscores becomes one `-`. |
| `--unpushed` | What to do when you're on the default branch and it has commits its upstream doesn't: `move` them onto the new branch and reset the default branch to its upstream, `push` them first, or `cancel`. Ignored in every other case. |

| Question | Pass |
| --- | --- |
| Name for the new branch | `<name>` |
| What to do with the default branch's unpushed commits | `--unpushed move\|push\|cancel` |

**Changes:**
- Fast-forwards the current branch to its upstream, when behind.
- Pushes the default branch's unpushed commits, with `--unpushed push`.
- Creates the branch and switches to it.
- Resets the default branch to its upstream, with `--unpushed move`.

**Prints:** `✅ Created '<branch>' from '<base>' (<sha>)`, then a line for each thing it fast-forwarded, pushed, moved, or carried over. When the name it used differs from the one given, a `↪ Named '<used>' (you gave '<given>')` line. `--unpushed cancel` prints `Cancelled. No changes made.` and exits 0.

When nngit can't tell which branch is the default, it skips the unpushed-commits check and says so.

Stops when:
- the folder isn't in a repository, or the repository has no commits
- the current branch's upstream was deleted from the remote, which usually means it was merged (switch to the default branch and pull)
- the current branch and its upstream have diverged (rebase or merge first)
- the name is empty, isn't a valid branch name, matches an existing local branch in any letter case, or already exists on a remote
- a step fails partway: the message lists the steps already done. If resetting the default branch was the failed step, it names the `git branch -f <default> <upstream>` command that finishes the move.
<!-- /command:new-branch -->

<!-- command:switch-branch -->
## switch-branch [in-progress]

```
nngit switch-branch [<search>] [--location local|remote|all] [--fetch]
```

Switches to a local branch, or creates a local branch tracking a remote one. When another worktree already has the branch checked out, it changes nothing in git and points to that folder instead.

| Flag | Meaning |
| --- | --- |
| `<search>` | A branch name. A whole name (any letter case) switches straight to that branch. A partial name narrows the list and still asks. Remote branches match without their remote prefix. |
| `--location` | Which branches to consider: `local` (default), `remote`, or `all`. |
| `--fetch` | Fetch every remote first. Without it, remote branches are as of the last fetch. |

| Question | Pass |
| --- | --- |
| Switch to which branch? | `<search>` with the branch's whole name |

**Changes:**
- A local branch not checked out anywhere: `git switch <branch>`.
- A remote branch: creates a local branch with the same short name, tracking it, and switches to it.
- A branch checked out in another worktree: nothing. It moves the terminal there when it can, otherwise prints `'<branch>' is checked out in another folder:` and `cd <path>`.
- From a linked worktree, choosing the default branch while no folder has it checked out switches the main folder instead, then moves there or prints `cd <path>`.

**Prints:** `✅ Switched to '<branch>'`, `✅ Created '<branch>' tracking '<remote/branch>' and switched to it`, or `✅ Switched <path> to '<branch>'`, plus the `cd <path>` line described above.

Stops when:
- the folder isn't in a repository
- `<search>` is the current branch
- nothing matches `<search>` (add `--location all` to include remote branches)
- there's no other branch to switch to
- git refuses the switch, for example because uncommitted changes would be overwritten (git's message is shown; nothing changed)
<!-- /command:switch-branch -->

<!-- command:delete-branch -->
## delete-branch

```
nngit delete-branch [<search>] [--all-merged]
```

Deletes local branches, and the worktree holding one when there is one. It never deletes the current branch, the default branch, or the branch checked out in the main folder, and never touches remote branches. It fetches first (see Fetching in `SKILL.md`).

A branch is finished when it's merged or squash-merged into the default branch, or its upstream was deleted from the remote. It is risky when its upstream was deleted, when it's unmerged and ahead of, diverged from, or without an upstream, or when its worktree has uncommitted changes, is locked, or has a process running inside it.

| Flag | Meaning |
| --- | --- |
| `<search>` | A branch name. A whole name (any letter case) selects that branch. A partial name narrows the list. |
| `--all-merged` | Select every finished branch, within the `<search>` matches when a search is given. |

| Question | Pass |
| --- | --- |
| Delete which branches? | `<search>` with one branch's whole name, or `--all-merged` |
| Delete these N branches? (with `--all-merged`) | `--yes` |
| Delete a risky branch anyway? (asked per branch) | `--yes` |

Without a terminal and without `--yes`, risky branches are skipped rather than stopping the run. There is no flag to name several branches.

**Deletes:**
- each selected branch, whether or not git considers it merged
- the worktree holding it, discarding that worktree's uncommitted changes and overriding its lock when the branch was approved
- then prunes git's worktree records

**Prints:** `🗑️ Deleted '<branch>' (was <sha>)` per branch, with `and its worktree <path>` when one was removed. Then `Couldn't delete '<branch>':` with git's output for each failure, `Skipped N: ...`, and one `Restore with: git branch <name> <sha>` line per deleted branch. `Nothing was deleted.` when nothing was. Failures and skips still exit 0.

`--all-merged` with no finished branches deletes nothing and asks nothing.

Stops when:
- the folder isn't in a repository
- nngit can't tell which branch is the default (run `git remote set-head origin --auto`, or set `init.defaultBranch`)
- nothing matches `<search>`, or the only matches are protected branches (the message says which protection applies)
- there's no branch that can be deleted at all
- the `--all-merged` list is declined
<!-- /command:delete-branch -->

<!-- command:new-worktree -->
## new-worktree

```
nngit new-worktree [<name>] [--from <ref>]
```

Creates a worktree for a new or existing branch at `<main folder>/.worktrees/<branch>`, with any `/` in the branch name turned into `-`, then moves the terminal there. When the branch already has a worktree, it only moves there. It fetches first (see Fetching in `SKILL.md`). The repository needs at least one commit.

| Flag | Meaning |
| --- | --- |
| `<name>` | An existing local branch, a remote branch (`login` or `origin/login`), or a new branch name. Matching tries the name as given, then lowercased with spaces and underscores turned into `-`. A remote branch with the same name as a local one means the local one. |
| `--from` | The branch, tag, or commit a new branch starts from. Defaults to the default branch, using its remote copy when there is one. Only for a new branch. |

| Question | Pass |
| --- | --- |
| Which branch should the new worktree have? | `<name>` |
| Name for the new branch | `<name>` |

**Creates:**
- the worktree folder, and the branch when it's new. A new branch tracks nothing. A remote branch gets a local branch tracking it.
- the line `.worktrees/` in the main folder's `.gitignore`, when that folder isn't already ignored. The file is created if needed and the change is left uncommitted.

**Prints:** `✅ Created a worktree for '<branch>' at <path>` with how the branch was set up, or `↪ '<branch>' already has a worktree at <path>`. `Added .worktrees/ to .gitignore (not committed)` when it did. When the terminal wasn't moved, the last line is `cd <path>`.

`--from` can't be used with a name that is an existing branch.

Stops when:
- the folder isn't in a repository, or the repository has no commits
- `--from` isn't a branch, tag, or commit, or is passed with an existing branch's name
- a new branch is needed, `--from` is missing, and nngit can't tell which branch is the default
- the branch is checked out in the main folder
- the name is empty, isn't a valid branch name, or differs from an existing branch only in letter case
- the worktree folder already exists (remove it, or run `git worktree prune` if it's left over)
- git refuses to add the worktree (git's message is shown)
- writing `.gitignore` fails: this comes after the worktree was created. Add `.worktrees/` to the file by hand, then run `nngit new-worktree <branch>` to move there.
<!-- /command:new-worktree -->
