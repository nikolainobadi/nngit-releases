# Report commands

These commands read the repository's history and print a report. They ask nothing, never fetch, and never change the repository. `replay-steps` saves its matches in your home folder.

Contents: activity · commit-summary · check-steps · replay-steps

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

It reads the test files each `predict` and `repair` changed, before and after the commit, with the test readers `commit-step` uses. The rules are the ones in `.nngit/steps.json` now, also for older commits.

**Prints:** for each phase, `Phase <n> (<count> steps)`, `Planned cycles:` from the record, then `Problems:` and `Differences:` when there are any. `Branch` follows when there are uncommitted changes. The last line is `Total: <n> problems, <n> differences in <n> phases`.

**Exit code:** 1 when there's any problem, 0 when there are only differences or nothing.

**When it finds a problem, stop and show the user the report.** Never amend, rebase, or reset commits, and never edit a record, to make it pass.

Problems:
- **Cycles:** a recorded cycle has no commits and the plan doesn't mark it `skipped: <reason>`; a cycle isn't finished (its last step is `red`, `stub`, `predict`, `break`, or a `repair` that only fixed the build); a step can't come after the one before it; a commit goes back to a cycle after a step of another one; a repeated `red` or `predict` has the wrong `Attempt`, or a first one has any.
- **Records:** a phase has no record; its record was changed, can't be read, was saved after the phase's first step, or starts from a commit that isn't in the branch's history. In that last case the phase's commits aren't checked.
- **Trailers:** a commit that changes test, production, flow, or build files has no step trailers; a commit has trailers `commit-step` doesn't write; a commit belongs to another plan or phase.
- **Files:** a step mixes test files with production or flow files, or holds a kind of file it doesn't take.
- **Predictions:** a `predict` changes anything besides lines that hold only a `PREDICT-FAIL` comment, or adds, deletes, or changes a file that no test reader covers.
- **Repairs:** a `repair` adds or renames a test, or changes or deletes a test its cycle's latest `predict` didn't name. A `repair` that only fixes the build can't delete a predicted test either, because it hasn't been seen failing yet. A test moved between files, a removed `PREDICT-FAIL` comment, and changes outside tests aren't reported.
- **Unread tests:** a `predict` or `repair` changes a test file that couldn't be read, because its test reader isn't registered, failed, or couldn't parse it. That commit's changes to tests aren't checked, but the other commits still are.

Differences:
- a recorded cycle was skipped, with the plan's reason
- a cycle has commits but isn't in the record
- a cycle took another sequence than the one recorded
- a `red` or `predict` is on attempt 3 or later
- the first `repair` after a `break` with `Expect-Build: fail` changes tests the prediction didn't name, which fixing compile errors allows
- a `repair` changes test files that no test reader covers, so their tests weren't checked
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

<!-- command:replay-steps -->
## replay-steps

```
nngit replay-steps [<commit> ... | --phase <n>... | --cycle <phase.cycle>... | --riskiest <n>] [--ignore-saved]
```

Builds and tests the branch's step commits again, each in a temporary clone of the repository, and compares the result with what the commit predicted. It's optional proof that the predictions were right, because it doesn't rely on `commit-step` having run. `check-steps` compares commits with the plan without running anything; this runs the tests and needs no plan file or record.

| Argument or flag | Meaning |
| --- | --- |
| `<commit> ...` | Replay only these step commits, given as SHAs or any other name git knows. |
| `--phase` | Replay only the steps of this plan phase, 1 or more. Repeat it for each phase. |
| `--cycle` | Replay only the steps of this cycle: two whole numbers of 1 or more joined by a dot, such as `2.1`. Repeat it for each cycle. |
| `--riskiest` | Replay only this many of the cycles most likely to hold a wrong prediction, 1 or more, plus every cycle with an amended or rebased commit (see **Riskiest cycles**). |
| `--ignore-saved` | Replay every chosen step, even one that already matched (see **Saved matches**). |

Commits, `--phase`, `--cycle` and `--riskiest` can't be combined with each other. `--ignore-saved` goes with any of them, or none. Without any of the four, every step commit on the branch is chosen. Chosen steps run once each, in the branch's order. `--phase` and `--cycle` match every plan on the branch, so with two plans `--phase 1` replays phase 1 of both.

The branch's commits are the ones after the default branch, using its remote copy (such as `origin/main`) when there is one. Fetch first if that copy may be out of date. Only committed work is replayed, so uncommitted changes are left out.

**It's slow:** every step but `docs` that has no saved match builds and tests every job. In nngit's own repository, 20 steps took about 6 and a half minutes, or about 20 seconds a step. A step whose build fails takes less, about 7 seconds. Replay only the phase, cycles or commits you want checked, and run a long replay in the background.

```
nngit replay-steps
nngit replay-steps 1a2b3c4 5d6e7f8
nngit replay-steps --phase 2
nngit replay-steps --cycle 2.1 --cycle 2.3
nngit replay-steps --riskiest 3 --ignore-saved
```

**What each step is compared with:** the build result its `Expect-Build` trailer gives, and the failing tests worked out from its own trailers and its cycle's earlier commits, as the table under **Expected failures** in `commit-step` (`references/changes.md`) says. A chosen step still uses the earlier commits that weren't chosen. The tests run through nnci, as **Build and tests** under `commit-step` says. The jobs come from the working tree's `.nnci/nnci.json`, also for commits made before that file existed. A job is left out of a step when its folder has no `Package.swift`, Xcode project or workspace at that commit.

**npm jobs are never replayed,** because the clone has no `node_modules`. When a commit has an npm job's `package.json`, a step that matches or couldn't be checked names the job: `Not replayed: <jobs>, because npm jobs can't run in the clone.` The step still matches when the other jobs gave everything it predicted. It couldn't be checked when a predicted test didn't fail in them, when the build should have failed but they all built, or when there were no other jobs. An unexpected test or build failure in the other jobs is still a mismatch. In a repository with only npm jobs, no step can be checked.

**Riskiest cycles:** `--riskiest` adds up these points for each cycle and picks the highest totals. Between equal totals, the cycle with more changed lines goes first, then the earlier one.

| Points | When the cycle | Shown as |
| --- | --- | --- |
| 3 | changes existing tests, with a `predict` or `break` step | `changes existing tests` |
| 3 | changes a Swift package in a job's folder that the package of another job depends on by path, read from the working tree | `changes <folder>, which other packages use` |
| 2 | changes 200 or more lines, or 10 or more files | `large change (<n> files, <n> lines)` |
| 1 | has 5 or more `Expect-Fail` tests in its commits | `<n> predicted failures` |
| 0, but always picked | has a commit that was amended or rebased | `<n> rewritten commits` |

A cycle with only `docs` steps is never picked. The picks are a guess about where to look: when they all match, that doesn't prove the rest of the branch does.

**Saved matches:** each step that matches is saved as soon as it finishes, so a second run, or a run after Ctrl+C, replays only what's left. A saved match counts only for the same commit, the same `swift --version` output and the same text in `.nnci/nnci.json`, so any edit to that file replays every step again. A step that didn't match or couldn't be checked is never saved. When `swift --version` fails, nothing is saved or looked up. Pass `--ignore-saved` when a test might be unreliable, because a saved match hides a test that only sometimes passes; new matches are still saved. A match that can't be saved shows the warning `Couldn't save this result: <detail>` and the replay carries on.

**Leaves behind:** `~/.nngit/replay-results.json` and an empty lock file beside it, `~/.nngit/replay-results.lock`. The results hold each match's commit SHA, Swift version, nnci config, failing tests with their messages, the npm jobs left out, and the time it was saved. Matches more than 90 days old are dropped when a new one is saved. Both files can be deleted safely when no replay is running: the steps are only replayed again. Don't edit the results by hand.

The clone doesn't stay. It's a `nngit-replay-<process ID>` folder in the temporary directory, deleted at the end and after a failure or Ctrl+C. The build folders Xcode made for it in `~/Library/Developer/Xcode/DerivedData` are deleted with it, and other projects' folders are kept. If Xcode is set to a custom DerivedData location, they stay there. No clone is made when every chosen step has a saved match. Your files, branches and commits aren't touched.

**Prints:** with `--riskiest`, first `Riskiest cycles:` and a line for each picked cycle, `<cycle>: <reasons>`, or `<cycle>: no risk signs`. Then a line for each step, `<short SHA> <cycle> <step>: <result>`, with the details indented below it. The last line is `Total: <n> matched, <n> didn't match, <n> couldn't be checked`. With saved matches, it starts `Total: <n> matched (<n> saved)`, and the first number includes them. When the whole branch was chosen, it's followed by how many other commits had no step trailers, if any. `docs` steps aren't in the totals.

| Result | Meaning |
| --- | --- |
| `matched` | The build passed and exactly the predicted tests failed, or none when none were predicted. |
| `didn't build, as expected` | The step has `Expect-Build: fail`, and the build failed. |
| `matched (saved)`, `didn't build, as expected (saved)` | The step had that result in an earlier run, so it wasn't replayed. Its details come from that run. |
| `no tests to run` | A `docs` step. |
| `didn't match` | The build result differs from the trailers, a job's results can't be trusted (such as after a crash), or other tests failed than predicted. The compiler errors, the reason the results can't be checked, or the unexpected and missing failures are listed. |
| `couldn't be checked` | None of the jobs' folders held a project at that commit, the step needed an npm job that was left out, or a `break` step's trailers contradict its cycle. Predicted tests that an npm job may hold are listed under `Expected to fail, but couldn't be confirmed:`. |

`Failed as predicted:` lists each predicted test that failed, with its `predicted:` reason and its `actual:` message. nngit doesn't judge whether they agree, so read them: a test that failed for another reason was a wrong prediction.

**Exit code:** 1 when any step didn't match or couldn't be checked, after replaying the rest and printing the whole report. 0 otherwise.

**When a step doesn't match, show the user the report.** Never amend, rebase, or reset commits to make it match. A package that depends on a folder outside the repository can't be built in the clone, so its steps report a failed build even when the commits are right.

Stops when (nothing is built):
- more than one of commits, `--phase`, `--cycle` and `--riskiest` is passed: `Pass commits, --phase, --cycle or --riskiest, not more than one of them.`
- `--phase` or `--riskiest` is below 1, or `--cycle` isn't two whole numbers of 1 or more joined by a dot
- the folder isn't in a repository
- `.nngit/steps.json` can't be read
- `.nnci/nnci.json` is missing, can't be read, or lists no jobs
- the current branch is the default branch
- the default branch can't be determined (set `init.defaultBranch` with `git config`)
- a named commit doesn't exist, isn't one of the branch's commits, or has no step trailers
- a phase or cycle passed has no step commits on the branch. The message lists the ones it has.
- none of the branch's commits has step trailers, such as after a squash-merge

It also stops partway when git or the disk fails, when nnci isn't installed, or when nnci stops before it finishes testing. The message says how many steps were replayed, and gives the clone's path if it couldn't be deleted; the reports of the finished steps aren't printed. Those that matched are saved, so the next run doesn't replay them.
<!-- /command:replay-steps -->
