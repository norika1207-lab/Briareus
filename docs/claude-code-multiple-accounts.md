# Claude Code with multiple accounts: work, personal, clients

Claude Code keeps its settings, history and sign-in in `~/.claude`. Point it at another folder and you have another account.

## Set up a second Claude Code account

Add one alias per account to `~/.zshrc`:

```bash
alias claude-work='CLAUDE_CONFIG_DIR=~/.claude-work claude'
alias claude-acme='CLAUDE_CONFIG_DIR=~/.claude-acme claude'
```

Open a new terminal and run `claude-work`. It asks you to sign in the first time. Type `/status` to see which account you are in. Both can run at the same time.

## What is separate

| | Separate per folder? |
|---|---|
| Settings | Yes |
| Conversations and `claude --resume` | Yes |
| claude.ai sign-in, or an API key | Yes |
| `CLAUDE.md` and `.claude` inside your project | No, they belong to the project |

## Just switch once

Type `/login` in Claude Code and sign in with the other account. Your terminal conversations stay in `~/.claude/projects`.

## The mistake an alias cannot catch

You type `claude` in a client's project when you meant `claude-acme`. Both work, so nothing warns you.

With Briareus you tie the client's folder to one account. A message sent there from another account is stopped before it goes out, in the terminal and in the desktop app.

---

[Briareus](../README.md) is the Mac app we make: several Claude accounts open at once, each in its own window. Free for 7 days, then US$19 once. [Download](https://github.com/norika1207-lab/Briareus/releases/latest) · [Try it in your browser](https://briareus.argonixy.com/demo.html)
