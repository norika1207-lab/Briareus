# Claude usage going down when you typed nothing

It happened to us. We had copied our Claude Code sessions to a second account, and both accounts were being used for the same work.

## Why Claude Code uses quota by itself

A session does not only answer when you type. It also replies when:

- a wake-up it scheduled for itself goes off
- a background command finishes
- another session sends it a message
- sub-agents it started report back

Each of these is a normal reply and uses quota.

## Find out if it is happening to you

1. Write down the number on your usage page.
2. Type nothing for 30 minutes and look again.
3. If it moved, open your recent sessions and look for replies that do not follow a message from you.

## Stop it

- Use each session in one account only. Archive it in the other.
- Tell the session to cancel its scheduled wake-ups before you move it.
- Quit the account you are not using with ⌘Q. Closing the window is not enough.

## Watch it on a Mac

Briareus shows each session's share of your usage and what started it. Its quota protection lets only one account use a Claude Code session at a time, so the same work is not counted on two accounts. It does not add usage.

---

[Briareus](../README.md) is the Mac app we make: several Claude accounts open at once, each in its own window. Free for 7 days, then US$19 once. [Download](https://github.com/norika1207-lab/Briareus/releases/latest) · [Try it in your browser](https://briareus.argonixy.com/demo.html)
