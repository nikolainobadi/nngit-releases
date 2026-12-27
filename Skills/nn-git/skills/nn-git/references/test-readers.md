# Test reader commands

`nngit test-reader` manages the commands that read test files nngit can't read itself. `commit-step` and `check-steps` need one to find tests and `PREDICT-FAIL` comments in any language but Swift, whose reader is built in under the name `swift`.

Contents: How a file gets its reader · test-reader add · test-reader list · test-reader remove · test-reader check · ~/.nngit/test-readers.json

`add`, `list` and `remove` run anywhere and don't use git. `check` runs in the repository that holds the file. None of them asks anything.

## How a file gets its reader

It takes two parts, so a repository can't make nngit run a command you haven't registered:

1. **The repository names a reader** for its test files, with a `testReaders` rule in `.nngit/steps.json` (see `references/changes.md`). The files also need the kind `test`.
2. **Each machine registers the command** that runs that reader, with `test-reader add`. One registration serves every repository.

The Mocha reader for JavaScript is in the GitHappens repository, in `test-readers/mocha`. Its README says how to install it, and `test-readers/contract/README.md` describes what a new reader must do.

Registering a reader changes what runs on the user's machine, so ask before adding, replacing or removing one.

<!-- command:test-reader add -->
## test-reader add

```
nngit test-reader add <name> --command <command> [--replace]
```

Registers the command that runs a reader. It doesn't run the command, so one that doesn't work is still registered: try it with `test-reader check`.

| Argument or flag | Meaning |
| --- | --- |
| `<name>` | The name `testReaders` rules use for the reader: lowercase letters, numbers and hyphens. Not `swift`. |
| `--command` | The shell command that runs the reader. Arguments are fine, but it must be one command, not a chain such as `a && b`. It runs in the folder nngit is run from, so use a name on the path or a full path. |
| `--replace` | Replace the command of a reader that's already registered. |

```
nngit test-reader add mocha --command mocha-test-reader
```

**Prints:** `Registered the test reader <name>.`, or `Replaced the command of the test reader <name>.` with the previous command, and then how to check it. The same name and command again changes nothing, says so, and exits 0.

Stops when (nothing is registered):
- `--command` is missing or empty
- the name has other characters, or is `swift`
- the name is registered with another command and `--replace` isn't passed. The message shows the current command.
- `~/.nngit/test-readers.json` can't be read or saved
<!-- /command:test-reader add -->

<!-- command:test-reader list -->
## test-reader list

```
nngit test-reader list
```

**Prints:** `swift (built in)`, then `<name>: <command>` for each registered reader, sorted by name. It doesn't run them, so a reader that doesn't work is still listed.

Stops when `~/.nngit/test-readers.json` can't be read.
<!-- /command:test-reader list -->

<!-- command:test-reader remove -->
## test-reader remove

```
nngit test-reader remove <name>
```

Removes a registration from this machine, for every repository. The reader's own files stay where they are.

**Prints:** `Removed the test reader <name>. Its command was: <command>`, so it can be registered again.

Stops when (nothing is removed):
- the name is `swift`, or isn't registered
- `~/.nngit/test-readers.json` can't be read or saved
<!-- /command:test-reader remove -->

<!-- command:test-reader check -->
## test-reader check

```
nngit test-reader check <file>
```

Shows the tests and prediction comments nngit reads in one file, as it is on disk. It changes nothing. Use it to try a reader, to copy a test's exact name, or to find out why a prediction was refused. It works for Swift files too.

`<file>` is a path from the current folder or a full path, inside the current repository.

```
nngit test-reader check functions/test/points.test.js
```

**Prints:**

```
functions/test/points.test.js
Kind: test
Reader: mocha

Tests:
  lines 5-7: Points parent/adds points
  lines 10-12: Points parent/denies reads by ${who} (named while the tests run, so it can't be predicted)

PREDICT-FAIL comments:
  line 4: names Points parent/adds points
```

- A comment that names no test shows `isn't directly above a test`, and one above a computed title shows `is above <title>, which can't be predicted`. `check` doesn't look at the comment's reason, so `commit-step` can still refuse one.
- Without tests or comments, it prints `No tests found.` or `No PREDICT-FAIL comments found.`
- A file of another kind is still read. Its `Kind:` line then says that the step commands ignore its tests until a path rule in `.nngit/steps.json` makes it a `test` file.

Stops when:
- the folder isn't in a repository, or the file doesn't exist or is outside it
- `.nngit/steps.json` can't be read
- no reader covers the file: it isn't Swift and no `testReaders` rule matches it
- the reader isn't registered, can't be found, fails, doesn't finish within 60 seconds, gives a response nngit can't use, or can't parse the file
<!-- /command:test-reader check -->

## ~/.nngit/test-readers.json

The registrations on this machine. Without the file, only `swift` is available.

```json
{
  "readers" : [
    {
      "command" : "mocha-test-reader",
      "name" : "mocha"
    }
  ]
}
```

Change it with `test-reader add` and `test-reader remove`, not by hand. If it can't be read, those commands stop instead of replacing it, and so does any step that needs a registered reader: fix the file, or delete it and register the readers again. nngit leaves an empty lock file beside it, `~/.nngit/test-readers.lock`.
