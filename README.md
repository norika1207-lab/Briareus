<p align="center"><a href="https://briareus.argonixy.com/"><img src="images/hero-en.webp" alt="Briareus for Mac: multiple Claude accounts open at once, work, personal and client, each in its own window" width="100%"></a></p>

<p align="center"><b>English</b> · <a href="README.zh-TW.md">繁體中文</a> · <a href="README.ja.md">日本語</a></p>

<h1 align="center">Briareus: run multiple Claude accounts on one Mac</h1>

<p align="center">Work, personal and client accounts, all signed in, each in its own window.<br>Claude Desktop, Claude Code, Codex and Grok.</p>

<p align="center">
<a href="https://github.com/norika1207-lab/Briareus/releases/latest"><img src="images/btn-download-en.png" height="46" alt="Download Briareus for Mac"></a>&nbsp;
<a href="https://briareus.argonixy.com/demo.html"><img src="images/btn-try-en.png" height="46" alt="Try Briareus in your browser"></a>&nbsp;
<a href="https://buy.polar.sh/polar_cl_XXM8cJcVojYN6kgirEtQOX2W1pFQzrQuhmPn40OdYCr"><img src="images/btn-buy-en.png" height="46" alt="Buy Briareus once for US$19"></a>
</p>

<p align="center"><sub>Free for 7 days, no key and no sign-up. macOS 12 or later, Apple silicon and Intel. Signed and notarized by Apple.</sub></p>

## What do you want to do?

| You want to | With Briareus |
|---|---|
| **Use two Claude accounts at the same time** | Add an account, sign in once, and both windows stay open |
| **Stop signing out of Claude to change account** | Click the other window. Nothing has to be switched |
| **Keep every client on their own Claude account** | Tie the client's folders to one account. A message from any other account is stopped |
| **Move Claude Code sessions to another account** | Tick them, press Send. Sub-sessions and sidebar groups come along |
| **Carry on the same work on another Mac** | Pair the two Macs once. Sessions that fell behind catch up by themselves |
| **Find out why Claude usage goes down by itself** | See which session is using it, and whether you or a scheduled wake-up started it |
| **Bill clients for Claude Code work** | Export one page per client each month, with days, hours and work done |
| **Run several Codex or Grok accounts** | Add them the same way, each with its own login |

## One Claude account per client, and no mix-ups

<img src="images/guard-en.webp" alt="A Claude Code message from the wrong account is stopped before it is sent. The client's own account goes through" width="100%">

One client pays for their own Claude account. Your own projects run on yours. All it takes is one wrong window.

Name the client, pick the account, choose the folders. From then on, a Claude Code message sent there from another account is stopped before it leaves, in the desktop app and in the terminal.

<img src="images/shot-clients.webp" alt="Claude Code time tracking per client: prompts, active hours and usage for each client in Briareus" width="100%">

At the end of the month, export a report. Each client gets a page to send with the invoice, with no other clients, account names or folder paths on it.

## Take your Claude Code sessions with you

<img src="images/shot-sessions.webp" alt="Move Claude Code sessions from one Claude account to another, with the accounts side by side" width="100%">

Signing in to another account normally leaves you with an empty sidebar. Briareus brings the sessions over, keeps sub-sessions under their parents and groups in order, then checks each one and lists anything missing. They stay visible in both accounts, and the one you moved from is marked Moved.

With quota protection on, a session belongs to one account at a time, so a copy left open somewhere cannot use quota on two accounts for the same work.

## Keep Claude Code sessions in sync between two Macs

<img src="images/shot-macs.webp" alt="Sync Claude Code sessions between two Macs: sessions on the office iMac that this Mac does not have yet" width="100%">

Start at the office, carry on at home. Pair the two Macs once with a code. After that, sessions that are only behind catch up every few minutes while Briareus is open on both, and you choose which of the others to bring over. Before copying, Briareus checks that they fit on your disk, and tells you how much is missing if they do not.

If both Macs added new work to the same session, Briareus keeps both copies and never overwrites either. Data goes straight from one Mac to the other, encrypted, with no server in between.

## See what is using your Claude quota

<img src="images/shot-usage.webp" alt="Claude usage monitor for Mac: 5-hour and weekly limits for each account, and which session is using quota by itself" width="100%">

The 5-hour and weekly numbers of every account are on one page and in the menu bar. Below them, each session's share, colored by what started it: your prompt, a scheduled wake-up, a background task, another session or a sub-agent. If a session keeps running by itself, you get a warning.

## Every account in one place

<img src="images/shot-accounts.webp" alt="Claude account manager for Mac showing several Claude accounts and a Codex account with what is left on each" width="100%">

Type a name, press add, sign in. Google sign-in returns to the right account. Already set up a second Claude by hand? Briareus finds it and takes it over, with no files to move.

## Claude, Codex and Grok

| | Claude | Codex | Grok |
|---|:---:|:---:|:---:|
| Several accounts open at once | ✓ | ✓ | ✓ |
| Tie a client's folders to an account | ✓ | | |
| Move sessions between accounts | ✓ | ✓ | |
| Sync sessions between two Macs | ✓ | ✓ | |
| One session, one account at a time | ✓ | ✓ | |
| Usage per session | ✓ | | |

## Install

[Download the latest version](https://github.com/norika1207-lab/Briareus/releases/latest), drag Briareus to Applications and open it. The trial starts by itself.

Or with [Homebrew](https://github.com/norika1207-lab/homebrew-tap):

```bash
brew install --cask norika1207-lab/tap/briareus
```

New versions install by themselves, after their signature is checked. Your accounts stay signed in.

**Price:** US$19 once. No subscription, no limit on accounts, and one key for every Mac you own. [Buy a key](https://buy.polar.sh/polar_cl_XXM8cJcVojYN6kgirEtQOX2W1pFQzrQuhmPn40OdYCr)

## Do you need it?

Not always. If two windows or two terminal commands are enough, there are free ways, and we wrote them down:

- [Two Claude accounts on one Mac, for free](docs/multiple-claude-accounts-mac.md)
- [Two Claude Code accounts in the terminal with CLAUDE_CONFIG_DIR](docs/claude-code-multiple-accounts.md)
- [Claude account switchers compared: claude-swap, claude-multi-desktop, CC Switch, Briareus](docs/claude-account-switchers-compared.md)
- [Claude usage going down when you typed nothing](docs/claude-usage-going-down.md)
- [One Claude account per client](docs/claude-account-per-client.md)

## Questions

<details open><summary><b>Can I be signed in to two Claude accounts on the same Mac?</b></summary><br>

Yes. Each account gets its own data folder, so all of them stay signed in and their windows stay open. The Claude you use now is left as it is.
</details>
<details><summary><b>Is there a Claude account switcher for Mac?</b></summary><br>

Briareus covers the same need, but nothing has to be switched. The accounts are open together, and the menu bar takes you to any of them.
</details>
<details><summary><b>Does it work with Claude Code?</b></summary><br>

Yes. Each account has its own Claude Code setup in the desktop app. Client folders are checked in the terminal too.
</details>
<details><summary><b>Can I use a work Claude account and a personal one side by side?</b></summary><br>

Yes, that is the most common setup. Tie your work folders to the work account and you cannot send from the wrong one by accident.
</details>
<details><summary><b>Will I get more Claude usage?</b></summary><br>

No. Each account keeps the limits its service gives it, and has to follow that service's terms. Briareus shows where your usage goes and stops the same work from being counted twice.
</details>
<details><summary><b>Are my passwords or chats sent to you?</b></summary><br>

No. You sign in inside the official apps, and that stays on your Mac. Activation sends your license key and an identifier for the Mac.
</details>
<details><summary><b>Is it open source?</b></summary><br>

No. It is commercial software. This repository holds the downloads, guides and <a href="https://github.com/norika1207-lab/Briareus/issues">issues</a>.
</details>
<details><summary><b>Does it run on Windows or Linux?</b></summary><br>

No, macOS 12 or later only. The <a href="docs/claude-account-switchers-compared.md">comparison</a> lists tools that do.
</details>
<details><summary><b>How do I remove it?</b></summary><br>

Turn off quota protection on the Usage page, then move the app to the Trash. Your official apps and their sessions stay where they are. <a href="https://briareus.argonixy.com/guide.html">The guide</a> has every step.
</details>

## More guides

[How to use Briareus](https://briareus.argonixy.com/guide.html) · [Switch accounts in Claude Code](https://briareus.argonixy.com/claude-code-switch-account.html) · [CLAUDE_CONFIG_DIR](https://briareus.argonixy.com/claude-config-dir.html) · [Claude Code sessions disappeared](https://briareus.argonixy.com/claude-code-sessions-disappeared.html) · [Move a session to another computer](https://briareus.argonixy.com/claude-code-move-session-to-another-computer.html) · [Several Codex accounts](https://briareus.argonixy.com/codex-multiple-accounts.html) · [Hours per client](https://briareus.argonixy.com/claude-code-time-tracking-per-client.html)

---

<p align="center"><sub>Made by <a href="https://argonixy.com/">Argonixy</a>, an independent studio in Taiwan. We also make <a href="https://argonixy.com/proteus/">Proteus</a>, which turns an old iMac into a screen for your other computers, and <a href="https://argonixy.com/mvkit/">mvkit</a>, for directing music videos with Claude Code and Codex.<br><br>Briareus is independent software, not affiliated with or endorsed by Anthropic, OpenAI or xAI. Claude, Codex and Grok are trademarks of their owners. Screenshots use sample data.</sub></p>
