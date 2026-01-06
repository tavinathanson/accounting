# CLAUDE.md

Instructions for Claude Code (or other AI assistants) when working with this repo. Customize these to fit your workflow.

---

## What this repo is

A reference system for tracking administrative, tax, and compliance state. It complements tools like QuickBooks, Gusto, and your bank.

---

## Core rules

**No secrets in the repo.** Reference sensitive values by variable name only (e.g., `MY_COMPANY_EIN`). Keep actual values in a separate, private location.

**Don't guess.** If something is unknown, add it to UNKNOWN.md and ask.

**Keep files in sync.** When you update one file, check if others need updates too.

---

## File guide

| File | What goes here |
|------|----------------|
| STATE.md | Current facts only |
| ENTITIES.md | Entity details and secret variable references |
| PROJECTS.md | Project status and money flow |
| DEADLINES.md | Recurring deadlines |
| DECISIONS.md | Append-only decision log with reasoning |
| UNKNOWN.md | Open questions; remove when resolved |
| NOTES.md | Temporary scratchpad |

---

## Customize this file

This is a starting point. Add rules that fit your situation:
- Specific entities or accounts to track
- Tools you use and how they connect
- Workflows for common tasks
- Anything else that helps your AI assistant help you
