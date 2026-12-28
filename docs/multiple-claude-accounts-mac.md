# How to use multiple Claude accounts on one Mac

Two Claude accounts, both signed in, both open. It is free if you do it by hand.

## Open a second Claude Desktop window

Clicking the Claude icon again only brings back the window you already have. Start a second copy with its own data folder:

```bash
open -n -a Claude --args --user-data-dir="$HOME/Claude-Work"
```

Sign in with the other account. The login and settings stay in that folder, so the same command opens the same account next time.

## Add a second account in the terminal

```bash
CLAUDE_CONFIG_DIR="$HOME/.claude-work" claude
```

More on this in [Claude Code with multiple accounts](claude-code-multiple-accounts.md).

## Three things that go wrong

**Google sign-in lands in the wrong window.** The browser hands the login back through a `claude://` link, and macOS may give it to the other Claude. Quit the other one first, or sign in with your email and the code.

**The new window has no sessions.** The sidebar is kept per account. Your conversations are still on disk.

**You copy a session, and both accounts keep running it.** Scheduled wake-ups in the first account do not stop. See [why Claude usage goes down by itself](claude-usage-going-down.md).

## When the free way is enough

If you want two windows and nothing else, use the command above. Free tools such as [claude-multi-desktop](https://github.com/jackson-cmd/claude-multi-desktop) and [claude-multiprofile](https://github.com/jmdarre-v/claude-multiprofile) also make a Dock icon for each account.

Briareus is for the part after that: bringing your sessions along, keeping client folders on the right account, and seeing which session is using quota.

---

[Briareus](../README.md) is the Mac app we make: several Claude accounts open at once, each in its own window. Free for 7 days, then US$19 once. [Download](https://github.com/norika1207-lab/Briareus/releases/latest) · [Try it in your browser](https://briareus.argonixy.com/demo.html)
