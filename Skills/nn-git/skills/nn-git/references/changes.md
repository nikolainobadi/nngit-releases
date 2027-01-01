# Commit and change commands

These commands throw away uncommitted changes, undo commits on the current branch, stop tracking ignored files, and commit. `undo` is a group: `nngit undo` alone runs `undo soft`, so `nngit undo 3` means `nngit undo soft 3`.

Contents: discard · undo soft · undo hard · stop-tracking · new-commit · ~/.nngit/config.json

Run every command in this file from any folder inside the repository's working tree.

Commands marked [in-progress] run the in-progress check from `SKILL.md`.

<!-- command:discard -->
## discard [in-progress]

```
nngit discard [--scope both|staged|unstaged] [-s|--select]
```

Throws away uncommitted changes in the whole repository, or in the files you pick. Ignored files are never touched. The branch needs at least one commit.

| Flag | Meaning |
| --- | --- |
| `--scope` | `both` (default): every staged and unstaged change, and untracked files. `staged`: unstages, keeping the edits on disk. `unstaged`: restores files to their staged state and removes untracked files. |
| `-s`, `--select` | Pick files from a list instead of discarding everything in scope. |

| Question | Pass |
| --- | --- |
| Discard which files? (with `--select`) | No flag. Without a terminal this always stops; leave out `--select`. |
| Continue? (lists every file that will change) | `--yes` |

**Changes:**
- `both`: `git reset --hard HEAD`, then removes untracked files.
- `staged`: unstages everything.
- `unstaged`: restores tracked files from the index, then removes untracked files.
- With `--select`, the same per picked file. A file the commit doesn't have is deleted, with any folders left empty.

**Prints:** `Discarded all changes.`, `Unstaged all staged changes.`, or `Discarded all unstaged changes.`; with `--select`, `Discarded N files.` or `Unstaged N files.` and a `Couldn't discard '<path>'` line per failure. A `Still here:` list follows when files remain. `No changes detected.` or `No <scope> changes to discard.` when there's nothing to do.

Stops when:
- the folder isn't in a repository, or the branch has no commits
- `--scope unstaged` without `--select` meets files with unresolved conflicts (resolve them, or use `--scope both`)
- the confirmation is declined, or nothing is picked
- removing untracked files fails: this comes after tracked changes were already discarded. Fix the problem, then run the same command again to remove them.
<!-- /command:discard -->

<!-- command:undo soft -->
## undo soft [in-progress]

```
nngit undo soft [<count>] [-s|--select] [--force]
```

Undoes the newest commits on the current branch and keeps their changes staged (`git reset --soft`). It reads history locally and never fetches. The branch needs at least two commits, since a first commit has nothing before it to go back to.

| Flag | Meaning |
| --- | --- |
| `<count>` | How many commits to undo, 1 to 10. Defaults to 1. |
| `-s`, `--select` | Pick the oldest commit to undo from the newest seven. |
| `--force` | Undo commits that are already pushed or were authored by someone else. |

| Question | Pass |
| --- | --- |
| Pick the oldest commit to undo (with `--select`) | No flag. Without a terminal this always stops; pass `<count>`. |
| Continue? (lists the commits, marks pushed ones and merges) | `--yes` |

A commit is pushed when its branch's upstream, or a same-named branch on a remote, already contains it. It is yours when its author name matches `user.name` or its email matches `user.email`, ignoring case.

**Changes:** moves the branch back to the commit before the oldest one undone. The undone changes are staged, mixed with anything already staged.

**Prints:** `Undid N commits:` with each commit, `Their changes are staged.`, and `To redo: git reset --soft <sha>`.

`<count>` and `--select` can't be passed together.

Stops when:
- `<count>` is outside 1 to 10
- the folder isn't in a repository
- files have unresolved conflicts (resolve them or run `nngit discard`)
- no branch is checked out
- the branch has no commits, has fewer commits than asked for, or only its first commit (with `--select`)
- a commit to undo was authored by someone else, or is already pushed, and `--force` wasn't passed. With `--select`, older commits past one of these are hidden instead unless `--force` is passed.
- the confirmation is declined
<!-- /command:undo soft -->

<!-- command:undo hard -->
## undo hard [in-progress]

```
nngit undo hard [<count>] [-s|--select] [--force]
```

The same as `undo soft`, except it throws the commits' changes away (`git reset --hard`). The tracked files must have no uncommitted changes, and untracked files are left alone. The undone commits can be brought back with the printed command until git cleans them up, about 30 days by default.

Flags, the questions, and what counts as pushed or yours are as in `undo soft`.

**Changes:** moves the branch back and resets the files to that commit. Just before the reset, it checks the tracked files again and stops without changes if any were edited since.

**Prints:** `Undid N commits:` with each commit, `Their changes are gone from your files.`, and `To redo: git reset --hard <sha>`.

Stops when:
- any of the `undo soft` stops apply
- tracked files have uncommitted changes, including conflicts (commit, stash, or run `nngit discard`). `--force` doesn't skip this.
- undoing would overwrite untracked or ignored files (move or delete them). `--force` doesn't skip this either, and with `--select` commits that would do so are always hidden.
<!-- /command:undo hard -->

<!-- command:stop-tracking -->
## stop-tracking [in-progress]

```
nngit stop-tracking [-s|--select]
```

Stops tracking files that the repository's `.gitignore` files ignore, keeping them on disk. Rules from `.git/info/exclude` or the global excludes file don't count. The removal is staged, not committed. Once it is committed and pushed, anyone who pulls has those files deleted from their working folder.

| Flag | Meaning |
| --- | --- |
| `-s`, `--select` | Pick files from a list instead of untracking every ignored file. |

| Question | Pass |
| --- | --- |
| Stop tracking which files? (with `--select`) | No flag. Without a terminal this always stops; leave out `--select`. |
| Continue? (lists the files) | `--yes` |

**Changes:** `git rm --cached` on the files. Files with staged changes and further edits on disk are skipped, because git won't untrack them.

**Prints:** `Stopped tracking N files. They're still on disk; commit to apply it.`, then any files skipped, files git refused to untrack (with git's output), and files still tracked. `No tracked files are ignored by .gitignore.` when there's nothing to do. A refusal from git still exits 0.

Stops when:
- the folder isn't in a repository
- the confirmation is declined, or nothing is picked
<!-- /command:stop-tracking -->

<!-- command:new-commit -->
## new-commit

```
nngit new-commit [-m|--message <text>]
```

Stages every change, including untracked files, and commits it. It builds and tests nothing. Without `--message`, it runs a generator command with the staged diff and the commit-message guidelines, and asks before committing the message it gets back. The generator and guidelines come from `~/.nngit/config.json` (see below). Without `--message`, the generator (`codex` by default) must be installed.

| Flag | Meaning |
| --- | --- |
| `-m`, `--message` | The commit message, used exactly as given. Skips the config, the generator, and the question. Can't be empty. |

| Question | Pass |
| --- | --- |
| Commit with this message? | `--yes` commits the first generated message. |
| Generate a different message, or cancel? (after declining) | No flag |

Without a terminal and without `--yes` or `--message`, it cancels: the staging area is restored, `Nothing was committed. Your staging area was restored.` is printed, and it exits 0.

**Creates:** without `--message`, when `~/.nngit/config.json` is missing, it writes the default config, and the default guidelines file `~/.nngit/guidelines/commit-message.md` when that is missing too. Both stay even if the commit doesn't happen.

**Prints:** `Created <path>` for each config file written, then `Committed N files: <message>`.

Stops when:
- the folder isn't in a repository
- files have unresolved conflicts
- there are no changes to commit
- without `--message`: the config can't be read (fix the JSON or delete the file to get the defaults back), the guidelines file doesn't exist, or the generator can't be found
- after staging: the generator fails or returns nothing, or `git commit` fails (a hook, for example). The staging area is restored before it stops. Pass `--message` to write the message yourself.
<!-- /command:new-commit -->

## ~/.nngit/config.json

`new-commit` reads this file unless `--message` is passed. `new-push` and `new-pr` use it the same way when you choose to commit from their question about uncommitted files. `new-pr` also reads it to find the agent that writes the pull request's title and summary, and `recap --summary` to find the one that writes its summary. Every key is required, even for those texts, which use only `commitMessage.generator`. A missing key, a value of the wrong type, or invalid JSON stops a commit and names the problem. Without a commit, `new-pr` carries on: it opens the pull request with only the commits and says why. `recap --summary` carries on too: it prints the list without a summary and says why.

Only writing a commit message creates the file, in `new-commit` or after choosing to commit in `new-push` or `new-pr`. Without it, the pull request's text and the recap's summary use the defaults shown here, and the file isn't created.

```json
{
  "commitMessage": {
    "generator": {
      "executable": "codex",
      "arguments": ["exec"]
    },
    "guidelinesPath": "~/.nngit/guidelines/commit-message.md"
  }
}
```

| Key | Shape | Effect |
| --- | --- | --- |
| `commitMessage.generator.executable` | string | The command that writes the commit message, the pull request's text for `new-pr`, and the summary for `recap --summary`. A name without `/` is looked up on the path. |
| `commitMessage.generator.arguments` | array of strings | Arguments passed to it. The prompt arrives on stdin, and stdout is the message, the pull request's text or the recap's summaries. For `recap --summary` the reply is JSON, which the prompt asks for. `recap` adds `--skip-git-repo-check` when the command is `codex` with `exec`, because it also runs outside a repository. |
| `commitMessage.guidelinesPath` | string | The guidelines file put in the prompt for a commit message. The pull request's text and the recap's summary don't use it. A leading `~` means the home folder. |
