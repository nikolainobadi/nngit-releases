# Commit and change commands

These commands throw away uncommitted changes, undo commits on the current branch, stop tracking ignored files, commit, record the start of a plan phase, and switch the step system's auto-mode. `undo` is a group: `nngit undo` alone runs `undo soft`, so `nngit undo 3` means `nngit undo soft 3`.

Contents: discard · undo soft · undo hard · stop-tracking · new-commit · commit-step · start-phase · auto-mode · ~/.nngit/config.json · ~/.nngit/step-system.json · .nngit/steps.json

Run every command in this file from any folder inside the repository's working tree, except `auto-mode`, which runs anywhere.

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

<!-- command:commit-step -->
## commit-step

```
nngit commit-step --message <text> --plan <name> --cycle <phase.cycle> --step <step> [--attempt <n>] [--expect-build fail] [--expect-fail <text>]...
```

Stages every change, including untracked files, and commits it with git trailers that say which step of a plan it finishes. It asks nothing. Run `git status --short` first: everything listed goes into the commit.

| Flag | Meaning |
| --- | --- |
| `--message` | The subject of the commit. One line, without trailers. |
| `--plan` | The short name of the plan, one line. |
| `--cycle` | Two whole numbers joined by a dot: the plan phase and the cycle within it, such as `2.1`. |
| `--step` | `red`, `stub`, `green`, `predict`, `break`, `repair`, `refactor`, `docs`, or `untested`. |
| `--attempt` | Which try this is at the prediction, 2 or more. Only on `red` and `predict`; leave it out on the first try. |
| `--expect-build` | `fail`: the build should fail after this step, because a test can't compile yet. Only on `red`, `predict` and `break`. Leave it out when the build should pass. |
| `--expect-fail` | A test that should fail after this step, and why: `"<suite>/<test> \| <reason>"`. A suite, a `/` and a test, then ` \| ` and a reason, none of them blank. The first `/` ends the suite, so a test's name may hold more of them. Spaces at either end of a name are part of it. One line, quoted because of the `\|`. Repeat it for each test. `none` says nothing should break. Any other form is refused. Not taken by `predict`, whose comments name its tests (below). |

`red` needs at least one `--expect-fail`, and it can't be `none`. `predict` takes no `--expect-fail` (see **Prediction comments**). `break` takes `--expect-fail none` when the cycle has no `predict` step, and no `--expect-fail` when it has one. Every other step, including `refactor`, may leave it out. `none` can't be combined with other values.

Each step may commit only some kinds of file. The kinds come from `.nngit/steps.json` and the defaults listed under it below. A renamed file is checked under its old path and its new one.

| Step | Kinds it may commit |
| --- | --- |
| `red`, `predict`, `repair` | `test`, `build` |
| `stub`, `green`, `break`, `refactor` | `production`, `flow`, `build` |
| `untested` | `production`, `flow`, `build`, `config` (never `test`) |
| `docs` | `docs` |

A commit with `test` files and `production` or `flow` files together is refused for every step. Commit config, scripts and CI changes in an `untested` step of their own. When a `config` file doesn't fit the step, the message adds that a test or production file needs a path rule in `.nngit/steps.json`. Ask the user before adding one.

**Existing tests at `red`.** A `red` only adds tests. It's refused, with nothing staged, when it changes, renames or deletes a test from before its cycle, and the message names each one. A changed expectation goes through `predict`, `break` and `repair` instead. A `red` may move a test to another file and change helpers, mocks and fixtures. It may also change or delete any test the cycle's earlier `red` steps added, so `--attempt 2` can fix its own tests. After a `repair` in the same cycle, the tests as that `repair` left them count as existing too.

**Test readers.** nngit finds tests and prediction comments with a test reader. Swift files use the built-in one, which reads Swift Testing tests. Other files need a `testReaders` rule in `.nngit/steps.json` and a reader registered on this machine. Only three steps read test files:

| Step | Reads |
| --- | --- |
| `red` | the changed test files, before the cycle and now |
| `predict`, `repair` | every test file, tracked or new, that mentions `PREDICT-FAIL` |

When a changed test file has no reader, these three steps still commit, and the output ends with `Not checked for changed tests, because no test reader covers them: <paths>`. That's fine for data files. For a file with tests, tell the user it needs a `testReaders` rule. When a reader fails or can't parse a file, the step stops with nothing staged.

**Build and tests.** Every step but `docs` builds and tests the repository's test jobs before anything is staged, all in one `nnci run`. That needs two things:

- **nnci installed:** `brew install nikolainobadi/nn/nnci`. If it's missing, tell the user instead of installing it yourself.
- **`.nnci/nnci.json` at the repository root,** committed. It lists the jobs, for Swift packages, Xcode projects or npm scripts, and every job in it runs. `nnci init` writes it, but only in a terminal. The nnci skill (`nnci:nnci`) describes the file and how to write it by hand.

nngit keeps nnci's results in a temporary folder, so the run adds no files to the repository. A test that fails and then passes on a retry still counts as failed. nngit doesn't show nnci's warnings, such as a test target that a job's test plan leaves out; run `nnci run` to see them.

The build must pass unless `--expect-build fail` is passed, and must fail when it is; either mismatch is refused with nothing staged. When the build passes, the failing tests must be exactly the ones the step expects (below), or the commit is refused with nothing staged. Tests are named `<suite>/<test>`: the test's type (nested types joined with `.`, the module for a test written as a free function), a `/`, then its `@Test` display name, or its function name with its argument labels when it has none, or a backticked function name without the backticks, such as `ParserTests/An empty file parses to nothing`, `ParserTests/emptyInput()` or `ParserTests/lines(count:)`. A failing XCTest test is named too, as `<class>/<method>()`, so `--expect-fail` can name it, but prediction comments and the check for changed tests at `red` don't cover XCTest. A step can take as long as the build and the tests.

**npm jobs.** A Mocha test is named after its `describe` titles joined by spaces, or its file's name without the last extension when it has none, such as `Points parent/adds points` or `index.test/starts empty`. A test file that can't load, such as one that requires a module that doesn't exist yet, counts as a failed build, so `--expect-build fail` works at `red`. Before the first step of a phase:

- **Ignore what the run leaves behind,** because `commit-step` stages everything git doesn't ignore: `node_modules/`, `*-debug.log` and `.nnci/results/`.
- **Install each npm job's packages** with `npm ci` in its folder, in every checkout or worktree. nnci stops without them, and `commit-step` stops with it.
- **Keep the ports of any emulators the tests use free** for the whole phase. A taken port gives results that can't be checked, which every step but `docs` refuses.

**Prediction comments.** A `predict` step names the tests the next change will break with a comment on the line above each test. In Swift, it goes above the `@Test` attribute, and other attributes may sit between them:

```swift
// PREDICT-FAIL: blank lines are no longer skipped
@Test func blankLines() { ... }
```

In JavaScript, it goes above the call that creates the test:

```js
// PREDICT-FAIL: only admins can add points now
it('adds points', () => { /* ... */ })
```

`commit-step --step predict` reads every test file a reader covers, tracked or new, and writes one `Expect-Fail: <suite>/<test> | <reason>` line per comment, in path order and then line order. The test is named the way the test run names it (see **Build and tests**). Every comment counts, not only new ones, so a retried `predict` keeps the comments the first try committed. A `predict` step is refused when the test files hold no such comment (if nothing should break, skip `predict` and pass `--expect-fail none` on the `break` step), when a comment isn't `PREDICT-FAIL: <reason>` with a reason, when it isn't directly above a test, or when its test's name can't be written as an `Expect-Fail` line because it holds ` | ` or a line break, or a part of it is blank. It's also refused when the test's title is worked out while the tests run, such as ``it(`denies ${who}`)``: no step can rename that test, so ask the user how to go on. `nngit test-reader check <file>` shows what nngit reads in a file. The comments stay through `break` and the first `repair` after a `break` with `Expect-Build: fail`; a `repair` that has to pass every test is refused while any `PREDICT-FAIL` comment remains in a test file, so remove them in that `repair`.

**Expected failures.** The earlier steps come from the trailers of the commits reachable from `HEAD` with the same `Plan` and `Cycle`, newest first, back to the first commit that has other trailers or none. Merge commits are skipped.

| Step | Tests that must fail when the build passes |
| --- | --- |
| `red` | its own `--expect-fail` tests |
| `stub` | the latest `red` step's tests |
| `predict` | the latest `red` step's tests, unless a `green`, `break`, `repair` or `refactor` came after it; otherwise none |
| `break` | the latest `predict` step's tests, so in a cycle with both sequences the `red` step's tests must pass; none when there's no `predict` |
| `repair` | the `predict` step's tests for the first `repair` after a `break` with `Expect-Build: fail`; none for any other |
| `green`, `refactor`, `untested` | none |

A refused commit lists the tests that failed but weren't expected and the expected ones that passed. At a `break` with both, check for a failed setup hook, such as `beforeEach`: it's reported under its own name, and the predicted tests may not have run. Discard the change, investigate, then retry: at a wrong `red` prediction, run `red` again with `--attempt`; when an earlier `red` or `predict` was wrong, commit a corrected one with `--attempt` before making the change again.

```
nngit commit-step --message "Test empty input" --plan parser --cycle 2.1 --step red --expect-fail "ParserTests/emptyInput() | parse isn't written yet"
nngit commit-step --message "Test the missing tokenizer" --plan parser --cycle 3.1 --step red --expect-build fail --expect-fail "TokenizerTests/Splits words | Tokenizer doesn't exist yet"
nngit commit-step --message "Predict the empty-line break" --plan parser --cycle 2.2 --step predict --attempt 2
```

**Commits:** the subject, a blank line, then `Plan:`, `Cycle:`, `Step:`, `Attempt:` when `--attempt` is passed, `Expect-Build: fail` when `--expect-build fail` is passed, and one `Expect-Fail:` line per value, in the order given, or per prediction comment on a `predict` step. Read them back with `git log -1 --format='%(trailers)'`.

**Prints:** `Committed N files: <message>`, with the whole message.

Stops when:
- a required flag is missing, or a value breaks one of the rules above
- the folder isn't in a repository
- files have unresolved conflicts
- there are no changes to commit
- the repository's `.nngit/steps.json` can't be read or isn't valid (see below)
- the changes hold `test` files together with `production` or `flow` files. The message lists both groups.
- a changed file is a kind the step can't commit (see the table above). The message names each file, its kind, and the steps that take it.
- the step is `red` and it changes, renames or deletes a test from before its cycle. Nothing is staged.
- the step is `red`, `predict` or `repair`, and a test reader it needs isn't registered, can't be found, doesn't finish within 60 seconds, fails, gives a response nngit can't use, or can't parse a file. The message says what to fix. Nothing is staged.
- the step isn't `docs` and `.nnci/nnci.json` is missing, can't be read, or lists no jobs
- nnci isn't installed: `nnci isn't installed, and nngit needs it to build and test.` Nothing is staged.
- nnci stops before it finishes testing, such as when a job's folder doesn't exist: `nnci stopped before it finished testing:` and nnci's own message. Nothing is staged.
- the build fails without `--expect-build fail`. The message names the job and the compiler's error lines. Nothing is staged.
- the build passes with `--expect-build fail`. Nothing is staged.
- a job's results can't be trusted, whatever the step expects, even with `--expect-build fail`: `the results of <job> can't be checked, because <cause>`. Nothing is staged. The cause is one of:
  - a test crashed, because tests that did nothing wrong may then be listed as failed
  - the build failed without an error in any file, such as when the scheme's name is wrong
  - the job failed without naming a failing test or a build error
- the build passes and the failing tests differ from the ones the step expects (see the table above). Nothing is staged.
- a `predict` step is passed `--expect-fail`, or its prediction comments break a rule under **Prediction comments**. Nothing is staged.
- a `repair` step that has to pass every test runs while `PREDICT-FAIL` comments remain in the test files. The message lists each one's path and line. Nothing is staged.
- a `break` step's `--expect-fail` doesn't fit the cycle: it names tests, it's left out when the cycle has no `predict`, or it's `none` when the cycle has one.
- after staging: `git commit` fails (a hook, for example). The staging area is restored before it stops, and the message says so if restoring failed too.
<!-- /command:commit-step -->

<!-- command:start-phase -->
## start-phase

```
nngit start-phase --plan-file <path> --phase <n>
```

Records the cycles planned for one phase of a plan in a git note on `HEAD`. Run it before the phase's first `commit-step`. It asks nothing, changes no files, and adds no commit to the branch.

| Flag | Meaning |
| --- | --- |
| `--plan-file` | The plan's Markdown file, named `<plan>-plan.md`. The part before `-plan.md` is the plan's name: pass the same name to `commit-step --plan`. A path that isn't a full path is read from the current folder. |
| `--phase` | The number in the plan's `## Phase <n>:` heading, 1 or more. |

The phase's cycles are the top-level bullets under its `**Cycles:**` label, up to `**Ends with:**` or the next heading. Text inside a code fence is ignored. Each bullet has one of these forms:

```
- **<phase>.<n> <name>** (<sequence>)
- **<phase>.<n> <name>** (<sequence>, skipped: <reason>)
```

The sequence is `new code`, `existing code`, `both`, `refactor`, `untested`, or `docs`. Skipped cycles are left out of the record.

```
nngit start-phase --plan-file .plans/parser-plan.md --phase 2
```

**The record** is JSON in the ref `refs/notes/nngit-steps/<plan>/<phase>`: the plan, the phase, every phase number in the plan, and each cycle's ID, name and sequence. The note stays on this machine unless the ref is pushed. Read it with `git notes --ref=refs/notes/nngit-steps/<plan>/<phase> show <commit>`. nngit never replaces a record.

**Removing a leftover record:** `git update-ref -d refs/notes/nngit-steps/<plan>/<phase>`. This is the user's decision, so never run it without asking, and never edit a record with `git notes`.

**Prints:** `Recorded Phase <n> of <plan>, starting from <commit>:` and a line for each cycle. When the phase already has the same record on the same commit, it prints that nothing changed and exits 0.

Stops when (nothing is recorded):
- a flag is missing, or `--phase` is below 1
- the folder isn't in a repository, or the repository has no commits
- the plan file can't be read, isn't named `<plan>-plan.md`, or its name can't be used in a git ref
- a bullet under **Cycles:** in any phase isn't in the form above, has an unknown sequence, has `skipped:` without a reason, has an ID from another phase, or repeats an ID
- the plan has no such phase. The message lists the ones it has.
- the phase has no cycles, or every one is skipped
- the phase has a record that doesn't match: other cycles or phases, another start commit, changed since it was written, or unreadable. If the phase has already started, keep the record. Otherwise ask the user whether to remove it.
- steps of the phase are already committed, looking back from `HEAD` to the newest commit that isn't a step of this plan. Tell the user the phase has no record.
- git can't save the note, for example because `user.name` and `user.email` aren't set
<!-- /command:start-phase -->

<!-- command:auto-mode -->
## auto-mode

```
nngit auto-mode [on|off]
```

Shows whether the step system's auto-mode is on, or turns it on or off. With it on, an agent that finishes a phase of a step plan clears its context and starts the next phase. With it off, the agent stops after each phase for the user's review. It's off until turned on. It asks nothing, and needs neither a terminal nor a git repository.

**Changing it is the user's choice.** Never run it with `on` or `off` unless the user asks. Running it without an argument is always fine.

| Argument | Meaning |
| --- | --- |
| `on` or `off` | The state to save. Leave it out to print the current state and change nothing. |

The setting is saved in `~/.nngit/step-system.json` (see below) and applies to every repository and tab.

**Prints:** without an argument, exactly `on` or `off`, so a script can compare it. After a change, `Auto-mode is on. The next phase starts by itself.` or `Auto-mode is off. The agent stops after each phase.`

Stops when:
- the argument isn't `on` or `off` (nothing is saved)
- there's no argument and the settings file can't be read: `Couldn't read <path>: <detail>.` Passing `on` or `off` replaces the file, so ask the user which one they want.
- the file can't be saved: `Couldn't save <path>: <detail>`
<!-- /command:auto-mode -->

## ~/.nngit/config.json

`new-commit` reads this file unless `--message` is passed. `new-push` and `new-pr` use it the same way when you choose to commit from their question about uncommitted files. `new-pr` also reads it to find the agent that writes the pull request's title and summary. Every key is required, even for that text, which uses only `commitMessage.generator`. A missing key, a value of the wrong type, or invalid JSON stops a commit and names the problem. Without a commit, `new-pr` carries on: it opens the pull request with only the commits and says why.

Only writing a commit message creates the file, in `new-commit` or after choosing to commit in `new-push` or `new-pr`. Without it, the pull request's text uses the defaults shown here and writes nothing.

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
| `commitMessage.generator.executable` | string | The command that writes the commit message, and the pull request's text for `new-pr`. A name without `/` is looked up on the path. |
| `commitMessage.generator.arguments` | array of strings | Arguments passed to it. The prompt arrives on stdin, and stdout is the message or the pull request's text. |
| `commitMessage.guidelinesPath` | string | The guidelines file put in the prompt for a commit message. The pull request's text doesn't use it. A leading `~` means the home folder. |

## ~/.nngit/step-system.json

`auto-mode` writes this file, and creates it the first time auto-mode is turned on or off. Change it with `nngit auto-mode on` or `off`, not by hand. Without the file, auto-mode is off.

```json
{
  "autoMode" : "on"
}
```

| Key | Shape | Effect |
| --- | --- | --- |
| `autoMode` | `on` or `off` | Whether the next phase starts by itself. Required when the file exists. |

## .nngit/steps.json

`commit-step` reads this file from the root of the repository, not the home folder. It's optional: without it, only the default file kinds below apply. The test jobs aren't in this file; they're in `.nnci/nnci.json` (see **Build and tests** under `commit-step`). If the file exists but isn't valid JSON, has a path rule without a `glob` or `kind`, names an unknown kind, or has a test reader rule without a `glob` or `reader`, `commit-step` stops before changing anything and names the problem. `check-steps` sorts files by the same rules, and stops for the same problems. `replay-steps` doesn't sort files, but stops for the same problems. `new-pr` uses only the path rules, to leave tests out of the diff it sends to the agent, and never stops for this file: when it can't be read, the rules are skipped. Commit the file with the repository.

```json
{
  "paths": [
    { "glob": "functions/test/**", "kind": "test" },
    { "glob": "functions/package*.json", "kind": "build" },
    { "glob": "functions/**", "kind": "production" },
    { "glob": "firestore.rules", "kind": "production" }
  ],
  "testReaders": [
    { "glob": "functions/test/**/*.js", "reader": "mocha" }
  ]
}
```

| Key | Shape | Effect |
| --- | --- | --- |
| `paths` | array of `{ "glob", "kind" }` | Rules checked in order before the defaults. The first rule whose glob matches a file sets its kind. Optional. |
| `paths[].glob` | string | A path from the repository root. `*` matches any part of one folder or file name, `**` matches any number of folders (including none), and anything else matches literally. The glob must match the whole path. |
| `paths[].kind` | `production`, `test`, `flow`, `docs`, `build`, or `config` | The kind the matching files get. |
| `testReaders` | array of `{ "glob", "reader" }` | Which test reader reads which files. The first rule whose glob matches a file wins. Optional: a `.swift` file that no rule matches uses the built-in `swift` reader, and any other file has none. |
| `testReaders[].glob` | string | As in `paths[].glob`. |
| `testReaders[].reader` | string | The name the reader is registered under, with `nngit test-reader add` on each machine (see `references/test-readers.md`). |

The order of `paths` matters: `functions/test/**` and `functions/package*.json` come before `functions/**`, which matches them too. Making the package files `build` lets either side of a cycle add a package. A `testReaders` rule doesn't make a file a test, so its files also need the kind `test`. Ask the user before changing this file, and commit it before the phase's first step.

Other keys are ignored, including the `swiftPackages` list that older versions of nngit read.

**Default kinds**, for files no rule matches, checked in this order:

| Kind | Files |
| --- | --- |
| `build` | `Package.swift`, `Package.resolved`, and anything inside a `*.xcodeproj` folder |
| `flow` | `.md` files inside a `Flows` folder |
| `test` | anything inside a `Tests` folder or a folder whose name ends in `Tests` |
| `production` | anything inside a `Sources` folder |
| `docs` | any other `.md` file |
| `config` | everything else, such as `.github/`, scripts and `.gitignore` |

Folders match at any depth, so `nngit/Sources/...` is production and `nngit/Flows/commit-step.md` is a flow file. An Xcode project usually keeps its code outside a `Sources` folder, so its files are `config` until a rule such as `{ "glob": "MyApp/**", "kind": "production" }` says otherwise. The same goes for JavaScript and rules files outside those folders.
