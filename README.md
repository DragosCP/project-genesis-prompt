# Project Genesis Prompt

> Stop your AI coding agent from breaking things on Day 3.

A universal prompt that gives AI coding agents **external memory**. Works with Cursor, Claude Code, Codex, Windsurf, Lovable, Antigravity, or any LLM-powered IDE.

---

## The Problem

AI coding agents are like junior developers with amnesia. They fix what's in front of them but forget the architectural constraints you set 50 messages ago. Then things break.

Day 1 feels magical. Day 3 feels like cleanup duty.

## The Solution

This prompt creates a simple documentation system (just markdown files) that your AI agent reads and updates **before and after every task**. It forces the agent to:

- Check what it's about to touch
- Trace dependencies deep (parents AND grandparents)
- Stop and ask before high-impact changes
- Update docs when it changes code

No more "I just changed a button and now auth is broken."

---

## What's Inside

### 1. Documentation Structure
The prompt creates 7 markdown files that act as your project's memory:

| File | Purpose |
|------|---------|
| `ARCHITECTURE.md` | Maps which features depend on what |
| `STATE-MANAGEMENT.md` | Tracks hooks, composables, data flow |
| `DATABASE.md` | Schema reference (columns, types, relationships) |
| `BUG-HISTORY.md` | Logs bugs, attempts, and fixes |
| `BACKLOG.md` | Pending features and ideas |
| `CHANGELOG.md` | What's been done |
| `PLAN.md` | Current active work |

### 2. The Quotation System
Before coding, the agent calculates a **complexity score**:

- **0-5 points:** Go ahead
- **6-14 points:** Proceed with warning
- **15+ points:** Stop and ask first

The agent "quotes" you the cost before it starts. High impact? It pauses and explains the risks.

### 3. The Agent Constitution
Six rules that prevent common failures:

1. **No-Regret Rule** — Verify edge cases before marking done
2. **Schema Handshake** — Never guess column names
3. **Documentation Tax** — No doc update = task incomplete
4. **Regression Tripwire** — Search for similar bugs after fixing one
5. **Impact Radius** — List everything affected before changing shared code
6. **Context Refresh** — Re-read docs after 20 messages

---

## How to Use

1. Copy the prompt from `PROJECT-GENESIS-PROMPT.md`
2. Paste it into your AI coding tool at the start of a project
3. Let the agent create the documentation structure
4. Start building

That's it. The agent handles the rest.

---

## Works With

- Cursor
- Claude Code
- Codex
- Windsurf
- Lovable
- Antigravity
- Any LLM-powered IDE or CLI

---

## Quick Start

Before pasting the prompt, add your project context:

```
Project Name: [Your Project]
Tech Stack: [React, Node, Python, etc.]
Database: [PostgreSQL, Supabase, MongoDB, etc.]
```

Then paste the full prompt from the `.md` file.

---

## Why This Works

| Without Genesis | With Genesis |
|-----------------|--------------|
| Agent guesses based on last 5 messages | Agent has a map of the whole system |
| Fixes one bug, creates two more | Checks ripple effects first |
| Hallucinates column names | Verifies schema before querying |
| Forgets constraints from earlier | Re-reads docs when context drifts |
| Marks tasks "done" too early | Documentation Tax forces completion |

---

## Contributing

Found a way to make it better? Open a PR or issue. This is a living document.

---

## License

MIT — use it however you want.

---

**Made for vibe coders who got tired of Day 3.**
