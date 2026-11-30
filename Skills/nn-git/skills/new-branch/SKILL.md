---
name: new-branch
description: Creates a new git branch with nngit new-branch instead of git checkout or git switch.
argument-hint: "[branch name or description of the work]"
disable-model-invocation: true
---

# new-branch

Create a branch with `nngit new-branch`, never with `git checkout -b`, `git switch -c`, or `git branch`. nngit fetches first, fast-forwards the current branch, carries uncommitted changes along, and refuses names that clash with an existing local or remote branch.

## Steps

1. Read the `new-branch` section of [../nn-git/references/branches.md](../nn-git/references/branches.md) and the "Before running anything" section of [../nn-git/SKILL.md](../nn-git/SKILL.md).
2. Pick the name:
   - If `$ARGUMENTS` is a branch name, use it as given.
   - If `$ARGUMENTS` describes the work, or is empty, derive a short kebab-case name from it or from the work discussed in this conversation. No prefix (`feature/`, `fix/`, usernames), no slashes, underscores, ticket numbers, or dates.
   - If there's nothing to derive a name from, ask for one.
3. Run `nngit new-branch <name>`. Leave out `--unpushed` and `--yes`.
4. If it stops because the default branch has commits its upstream doesn't (the message ends `Pass --unpushed with one of: move, push, cancel.`), show the listed commits and ask whether to `move` the commits onto the new branch, `push` them first, or `cancel`, then run again with `--unpushed <choice>`.
5. For any other stop, report the message and what it says to do. Don't fall back to plain git.
6. Report the `✅ Created` line, and the `↪ Named` line when nngit changed the name.
