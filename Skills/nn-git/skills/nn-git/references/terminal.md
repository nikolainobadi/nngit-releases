# Terminal

Commands that act on the terminal tab they run in, not on a repository.

<!-- command:clear-context -->
## clear-context

```
nngit clear-context [--prompt <text>]
```

Types `/clear` into the ShellBoss tab it runs in and presses Return. With `--prompt`, it then types that text and presses Return. It asks nothing, and it needs neither a terminal nor a git repository.

**Where to run it:** from a Claude Code hook that fires when Claude's turn ends. It types into whatever the tab is running, so at a shell prompt `/clear` goes to the shell. Don't run it from an agent's shell unless the user asks: it clears the session that runs it.

| Flag | Meaning |
| --- | --- |
| `--prompt` | One line to submit after `/clear`, such as a slash command. Leave it out to only send `/clear`. |

```
nngit clear-context --prompt "/nn-agent-steps:step-phase"
```

**Prints:** `Sent /clear to this tab.`, or `Sent /clear and the prompt to this tab.` This means the text was sent, not that the context was cleared, which nngit can't see. Text already in the input box ends up in front of `/clear`, so it's submitted as an ordinary prompt and nothing is cleared.

Stops when:
- `--prompt` is blank or contains a line break (nothing is typed)
- the command isn't running in a ShellBoss tab (nothing is typed)
- ShellBoss can't be reached or refuses the text: `Couldn't send /clear: <detail>`. The prompt isn't sent.
- `/clear` was sent but the prompt couldn't be: `Sent /clear, but couldn't send the prompt: <detail>`. The message repeats the prompt so the user can type it.
<!-- /command:clear-context -->
