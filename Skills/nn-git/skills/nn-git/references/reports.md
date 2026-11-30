# Report commands

These commands read the repository's history and print a summary. They ask nothing, change nothing, and never fetch.

Contents: activity · commit-summary

Run them from any folder inside the repository's working tree.

<!-- command:activity -->
## activity

```
nngit activity [-d|--days <n>] [-v|--verbose] [--everyone]
```

Shows how much work landed over the last few days: commits, files changed, lines added and removed, and a size score with a letter grade. It counts commits on the default branch, local branches not yet merged into it, and the current branch. Days follow the Mac's local time zone. Merge commits, lock files, and generated files (`Package.resolved`, `package-lock.json`, `*.lock`, `*.xcodeproj/`, `*.xcworkspace/`, `xcuserdata/`, `.build/`, `Pods/`) aren't counted.

| Flag | Meaning |
| --- | --- |
| `-d`, `--days` | Calendar days to cover, counting today. Defaults to 1. Must be 1 or more. |
| `-v`, `--verbose` | Add a day-by-day breakdown. Only shown when `--days` is 2 or more. |
| `--everyone` | Count every author's commits, not only those matching git's `user.email`. |

**Prints:** `Activity Report (today, <date>)` or `(last N days, <first> to <last>)`, which branches were counted, `Commits:`, `Files changed:`, `Lines: +A / -D`, and `Score: <n> · grade <S..F>, <meaning>`. When nothing matches, `No commits from you today.` or the like. A repository with no commits prints `This repository has no commits yet.` and exits 0.

Stops when:
- the folder isn't in a repository
- git has no `user.email` and `--everyone` wasn't passed
- `--days` is below 1
<!-- /command:activity -->

<!-- command:commit-summary -->
## commit-summary

```
nngit commit-summary [--base <ref>]
```

Lists the commits on the current branch since it left its base, oldest first, with the files and lines each one changed. Merge commits are left out, and a renamed file counts as one deleted and one added.

| Flag | Meaning |
| --- | --- |
| `--base` | The branch, tag, or commit to compare against. Defaults to the default branch, using its remote copy when there is one. Passing it skips the default-branch checks, so it also works on the default branch. |

**Prints:** `Commits on <branch> since <base> (<count>)`, one line per commit (short sha, date, subject, `+added ~modified -deleted files`, `+lines/-lines`), and a `Total:` line. Subjects are shortened only on a terminal. `No commits on <branch> since <base>.` when there are none.

Stops when:
- the folder isn't in a repository, or it has no commits
- `--base` doesn't name a branch, tag, or commit
- no `--base` was given and nngit can't tell which branch is the default (pass `--base`, or set `init.defaultBranch`)
- no `--base` was given and the current branch is the default branch
<!-- /command:commit-summary -->
