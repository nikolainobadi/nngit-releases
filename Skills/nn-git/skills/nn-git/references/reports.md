# Report commands

These commands print a report. They ask nothing, never fetch, and never change a repository. `activity` and `commit-summary` read one repository's history, and `recap` reads the user's merged pull requests from GitHub.

Contents: activity · commit-summary · recap

Run `activity` and `commit-summary` from any folder inside the repository's working tree. `recap` runs from any folder, inside a repository or not.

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

Lists the commits on the current branch since it left its base, oldest first, with the files and lines each one changed. Merge commits are left out, and a renamed file counts as one deleted and one added. It changes nothing.

**Pass `--non-interactive` to print only the list,** which is what an agent should do. Otherwise, when stdin and stdout are both a terminal, a browser opens before the list prints (below).

| Flag | Meaning |
| --- | --- |
| `--base` | The branch, tag, or commit to compare against. Defaults to the default branch, using its remote copy when there is one. Passing it skips the default-branch checks, so it also works on the default branch. |

**The browser** lists the commits on the left, oldest first. On the right it shows the highlighted commit's date, its file and line totals, its full message with any trailers, and each file: `A`, `M`, or `D`, its lines added and deleted (or `binary`), and its path. Anything past the bottom of the screen is cut off. Enter and `q` both close it, and the list prints either way. It doesn't open when the output is piped or sent to a file, or when the branch has no commits. `--yes` doesn't skip it.

**Prints:** `Commits on <branch> since <base> (<count>)`, one line per commit (short sha, date, subject, `+added ~modified -deleted files`, `+lines/-lines`), and a `Total:` line. Subjects are shortened only on a terminal. `No commits on <branch> since <base>.` when there are none.

Stops when:
- the folder isn't in a repository, or it has no commits
- `--base` doesn't name a branch, tag, or commit
- no `--base` was given and nngit can't tell which branch is the default (pass `--base`, or set `init.defaultBranch`)
- no `--base` was given and the current branch is the default branch
<!-- /command:commit-summary -->

<!-- command:recap -->
## recap

```
nngit recap [-d|--days <n> | --yesterday] [--summary]
```

Lists the pull requests merged today, across all the user's GitHub repositories, grouped by project. Only pull requests the user opened count, whoever merged them. Commits pushed without a pull request and pull requests that are still open aren't listed. It searches GitHub through `gh`, which must be installed and logged in. Days follow the Mac's local time zone.

| Flag | Meaning |
| --- | --- |
| `-d`, `--days` | Calendar days to cover, counting today. Defaults to 1, which is today since midnight. Must be 1 or more. |
| `--yesterday` | Cover only yesterday. |
| `--summary` | Have an agent write a short summary of the whole period, and one for each project with three or more pull requests. Works with every period. |

Never pass `--days` and `--yesterday` together.

**Pass `--summary` only when the user asks for nngit's own summary.** Otherwise run `recap` without it and sum up the list yourself, which saves running a second agent. With the flag:
- The agent is the one set in `~/.nngit/config.json`, or `codex exec` without that file (see `changes.md`). `recap` reads the file but never creates it.
- It gets the period, and each project's name, totals and pull request titles. No diffs are sent.
- A project with one or two pull requests never gets its own summary, because the titles already say it. That isn't a failure.
- When the agent isn't installed, the config can't be read, writing fails, or the agent's reply can't be read, the list is printed anyway, without any summary, and the command exits 0. It also exits 0 when the reply leaves out only some projects' summaries.
- A period with no merged pull requests runs no agent.
- The agent is told to keep the summary of the period general, without naming projects, and to leave small work out of a project's summary. Look in the list for everything that was merged.

**Prints:**
- `Recap (today, <date>)`, `(yesterday, <date>)`, or `(last N days, <first> to <last>)`, then `<n> pull requests merged in <n> projects · <n> files · +<added> / -<deleted>`. Those files and lines are the total of all projects, so don't add up the projects yourself.
- With `--summary`, the summary of the whole period, between that line and the first project.
- Each project as `<name> (<count>) · <n> files · +<added> / -<deleted>`, the one with the most pull requests first, with a `#<number>  <title>` line for each pull request, the most recently merged first. With `--summary`, a project's own summary comes between its heading and its pull requests. Repositories that share a name are shown as `<owner>/<name>`.
- The files and lines, in the total and for each project, are GitHub's numbers for each pull request, added up. A file counts once for each pull request that changed it, and lock files and generated files count too, so they can differ from `activity`.
- Only one line, without totals, when nothing was merged, such as `You merged no pull requests today.`, and exits 0.
- A line after the list saying that some are missing, when the search returns 1000 pull requests, the most GitHub returns. Tell the user the recap is incomplete, and pass a smaller `--days` to see them all.
- `No summary: <reason>` as the last line, when `--summary` was passed and no summary could be written. Tell the user why.
- `The agent's reply had no summary for <project>, <project>.` as the last line, when only those projects' summaries are missing. Tell the user which projects they are, and that the rest of the recap is complete, unless the line about missing pull requests is there too.

Stops when:
- `gh` isn't installed or isn't logged in (install it, then run `gh auth login`)
- GitHub can't be searched; the message holds the reason (check the connection, then run it again)
- `--days` is below 1
- `--days` and `--yesterday` are both passed
<!-- /command:recap -->
