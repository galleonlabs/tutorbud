# TutorBud for Claude, ChatGPT and Codex

[TutorBud](https://tutorbud.co.uk) is a free booking page and diary for private tutors in the UK. This plugin lets the assistant you already use work with your diary.

Try saying:

- "What's on this week, and who still owes me?"
- "Get me ready for Isla's lesson."
- "Help me write up today's lessons."
- "Write a short end of term letter to each family from my notes."

Write-ups wait in TutorBud for you to check. Nothing is saved to a pupil's record or shown to a family until you say yes.

## Before you start

You need a TutorBud page. It's free, and takes a couple of minutes at [tutorbud.co.uk/signup](https://tutorbud.co.uk/signup). The first time you use the plugin, you sign in to TutorBud and choose whether the assistant can only look, or can make changes too.

## Install

**Claude, the easy way:** open [TutorBud in Claude's directory](https://claude.ai/directory/connectors/tutorbud-uk), choose Add, then Connect. That gives Claude your diary. The plugin below adds the ready-made jobs.

**Claude (web and desktop):** open [Customize, then Plugins](https://claude.ai/customize/plugins), choose Add marketplace and enter `galleonlabs/tutorbud`.

**Claude Code**

```bash
claude plugin marketplace add galleonlabs/tutorbud
claude plugin install tutorbud@tutorbud
```

**Codex**

```bash
codex plugin marketplace add galleonlabs/tutorbud
codex plugin add tutorbud@tutorbud
```

**Gemini CLI**

```bash
gemini extensions install https://github.com/galleonlabs/tutorbud
```

Any other app that speaks MCP over HTTP can use `https://tutorbud.co.uk/mcp`. There's more help at [tutorbud.co.uk/help/ai-assistants](https://tutorbud.co.uk/help/ai-assistants).

## What's in it

| Job | What it does |
| --- | --- |
| Plan my week | Lessons by day, where each pupil left off, and anything to sort out |
| Get ready | Last time, homework and your plan for one pupil, with a warm-up saved on the lesson |
| Write up lessons | Turns what you say into a write-up for you to check |
| End of term letters | Drafts a letter for each family from your notes, for you to edit and send |

## What it can see

Pupils' first names, lesson times, notes, goals, progress, homework, your plans and what's left to pay. It never sees saved contact details or bank details, though it can read anything you've typed into a note. Your assistant's provider handles what it reads under your agreement with them.

It can't message a family, take a payment or move money. Lessons you book, move or cancel, notes and payments you record save straight away, and you can undo diary changes for 24 hours. Disconnect at any time in TutorBud under Settings, AI assistants.

Read the [privacy page](https://tutorbud.co.uk/privacy), or [ask us something](https://tutorbud.co.uk/help).

MIT licence for this repository.
