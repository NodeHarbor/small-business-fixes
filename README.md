# Small-business fixes, as Claude skills

Five skills that walk a small business through five fixes it can set up in a week. Each one matches a chapter of the free guide at [nodeharbor.io/guide](https://nodeharbor.io/guide).

A skill is a short set of instructions Claude loads when the task comes up. You say "help me set up missed-call text back" and Claude asks the right questions, gives you the steps for the system you have, and writes the messages.

| Skill | What it helps you set up |
|---|---|
| [missed-call-text-back](skills/missed-call-text-back) | An automatic text to anyone whose call you missed |
| [quote-follow-up](skills/quote-follow-up) | Follow-ups on quotes at 3, 7 and 14 days |
| [overdue-invoice-reminders](skills/overdue-invoice-reminders) | Reminders for unpaid invoices in QuickBooks Online or Business Central |
| [vendor-invoice-inbox](skills/vendor-invoice-inbox) | One mailbox for vendor invoices, saved to SharePoint |
| [first-draft-reply](skills/first-draft-reply) | A first draft of a customer email from your rough notes |

## What these do and don't do

They guide you and write things for you. They do not log in to your phone system, Microsoft 365 or accounting software, and they never send anything on your behalf. You make the changes; a person approves anything that reaches a customer.

## Install

**Claude apps (claude.ai, desktop):** download this repository as a ZIP, then zip one skill folder on its own (for example `missed-call-text-back`, with `SKILL.md` inside it) and upload it under Settings → Capabilities → Skills. Skills need to be enabled on your plan.

**Claude Code, as a plugin (easiest):** this repository is also a plugin marketplace. In Claude Code, run:

```
/plugin install small-business-fixes --marketplace NodeHarbor/small-business-fixes
```

That one-step form needs Claude Code 2.1.275 or later. On older versions, add the marketplace first and then install:

```
/plugin marketplace add NodeHarbor/small-business-fixes
/plugin install small-business-fixes@nodeharbor
```

**Claude Code, by hand:** copy the skill folders into `~/.claude/skills/`:

```bash
git clone https://github.com/NodeHarbor/small-business-fixes.git
cp -r small-business-fixes/skills/* ~/.claude/skills/
```

Menus and feature names in Claude change. If the steps above don't match what you see, search Claude's help for "skills".

## Using other AI tools

The skills are plain Markdown. Paste the contents of a `SKILL.md` into ChatGPT, Copilot or any other assistant as the first message and it will follow the same steps.

## Who made this

Mike Grandori, [Node Harbor](https://nodeharbor.io). I build automations for small businesses on Microsoft Power Platform, Microsoft 365 and Azure, and run hands-on AI workshops for teams. If you outgrow the do-it-yourself version of any of these, that is the work I do.

## License

MIT. Use them, change them, share them.
