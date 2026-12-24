# Report commands

These commands read the repository's history and print a report. They ask nothing, change nothing, and never fetch.

Contents: activity · commit-summary · check-steps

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

<!-- command:check-steps -->
## check-steps

```
nngit check-steps --plan-file <path> [--phase <n>]
```

Compares the commits made with `commit-step` with the cycles `start-phase` recorded for each phase of a plan. It runs no build or tests. Run it when a phase is finished, and once more without `--phase` before the branch is squashed, since squashing removes the step commits.

| Flag | Meaning |
| --- | --- |
| `--plan-file` | The plan's Markdown file, named `<plan>-plan.md`. A path that isn't a full path is read from the current folder. |
| `--phase` | Check only this phase, 1 or more. Without it, every phase in the plan or in any record is checked, so a phase that hasn't started is a problem. |

A phase's commits run from the commit its record starts from to the next recorded phase's, or to `HEAD`. Commits before the first record aren't checked.

```
nngit check-steps --plan-file .plans/parser-plan.md --phase 2
```

**Prints:** for each phase, `Phase <n> (<count> steps)`, `Planned cycles:` from the record, then `Problems:` and `Differences:` when there are any. `Branch` follows when there are uncommitted changes. The last line is `Total: <n> problems, <n> differences in <n> phases`.

**Exit code:** 1 when there's any problem, 0 when there are only differences or nothing.

**When it finds a problem, stop and show the user the report.** Never amend, rebase, or reset commits, and never edit a record, to make it pass.

Problems:
- **Cycles:** a recorded cycle has no commits and the plan doesn't mark it `skipped: <reason>`; a cycle isn't finished (its last step is `red`, `stub`, `predict`, `break`, or a `repair` that only fixed the build); a step can't come after the one before it; a commit goes back to a cycle after a step of another one; a repeated `red` or `predict` has the wrong `Attempt`, or a first one has any.
- **Records:** a phase has no record; its record was changed, can't be read, was saved after the phase's first step, or starts from a commit that isn't in the branch's history. In that last case the phase's commits aren't checked.
- **Trailers:** a commit that changes test, production, flow, or build files has no step trailers; a commit has trailers `commit-step` doesn't write; a commit belongs to another plan or phase.
- **Files:** a step mixes test files with production or flow files, or holds a kind of file it doesn't take.
- **Predictions:** a `predict` changes anything besides lines that hold only a `PREDICT-FAIL` comment, or adds, deletes, or changes a file that isn't Swift.
- **Repairs:** a `repair` adds or renames a test, or changes or deletes a test its cycle's latest `predict` didn't name. A `repair` that only fixes the build can't delete a predicted test either, because it hasn't been seen failing yet. A test moved between files, a removed `PREDICT-FAIL` comment, and changes outside tests aren't reported. Only Swift Testing tests are read.

Differences:
- a recorded cycle was skipped, with the plan's reason
- a cycle has commits but isn't in the record
- a cycle took another sequence than the one recorded
- a `red` or `predict` is on attempt 3 or later
- the first `repair` after a `break` with `Expect-Build: fail` changes tests the prediction didn't name, which fixing compile errors allows
- a commit without step trailers changes no code
- a commit changes `.nngit/steps.json`, so earlier files may be sorted by different rules
- a merge commit, whose changes aren't checked
- uncommitted changes, which aren't checked

Stops when:
- the folder isn't in a repository
- the plan file can't be read, isn't named `<plan>-plan.md`, or has a line under `**Cycles:**` that isn't a valid cycle
- `.nngit/steps.json` can't be read
- `--phase` is below 1, or neither the plan nor any record has that phase
- no phase of the plan has a record
<!-- /command:check-steps -->
