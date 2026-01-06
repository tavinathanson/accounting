# accounting

A template for tracking your administrative, tax, and compliance state in a git repo. Designed to work well with AI assistants like Claude.

## Disclaimer

**This is not legal, tax, or financial advice.** This repo is a personal organizational tool: a structured way to track facts about your situation.

- Consult a licensed attorney for legal questions
- Consult a licensed CPA or tax professional for tax questions
- Consult a licensed financial advisor for financial questions

**No warranties.** This template is provided "as-is" without any warranty. The authors are not liable for any decisions you make based on using this system. See [LICENSE](LICENSE) for full terms.

**You are responsible** for verifying all information, meeting all deadlines, and making sound decisions for your situation.

---

## What this is

A reference system for tracking:
- Legal entities and their statuses
- Projects and how money flows through them
- Compliance deadlines and obligations
- Key decisions and their reasoning
- Things you don't know yet; unknowns are first-class citizens

This **complements** operational tools like QuickBooks, Gusto, or your bank. It does not replace them.

## What this is NOT

- Not a bookkeeping system
- Not a source of truth for transactions
- Not a secrets store (EINs, SSNs, account numbers stay outside the repo)
- Not a task manager
- Not a place for speculation

## Core files

| File | Purpose |
|------|---------|
| `STATE.md` | Current facts. What's true right now. |
| `ENTITIES.md` | Legal entities with confirmed facts and secret references. |
| `PROJECTS.md` | Projects, their status, and money flow. |
| `DEADLINES.md` | Recurring compliance deadlines. |
| `DECISIONS.md` | Append-only log of decisions with reasoning. |
| `UNKNOWN.md` | Things you should know but don't yet. |
| `NOTES.md` | Scratchpad for temporary context. |
| `CLAUDE.md` | Instructions for AI assistants. |
| `secrets.template` | Template for your secrets file (kept outside repo). |

## Getting started

1. Fork or clone this template
2. Set up secrets:
   ```bash
   mkdir ../accounting.secrets
   cp secrets.template ../accounting.secrets/secrets
   # Edit the secrets file with your actual values
   ```
3. Update the template files with your information
4. Start with what you know, add unknowns as you discover them

## Key principles

**Never include secrets.** EINs, SSNs, account numbers, and credentials live in a separate directory outside this repo. Reference them by variable name only (e.g., `MY_COMPANY_EIN`).

**Unknowns are valuable.** If you don't know something, add it to UNKNOWN.md. This prevents assumptions and guides future inquiry.

**Decisions get recorded.** When you make a choice, write down why in DECISIONS.md. Your future self will thank you.

**State is current truth.** STATE.md reflects what's true now, not history. Keep it clean.

## Ideas to make it your own

- Add a `FILINGS-YYYY.md` to track year-specific filing status
- Add a `records/` directory for memos and supporting documentation
- Add a `RESOURCES.md` for links to portals and tools you use frequently
- Add calculation helpers if you need to aggregate data for tax prep
- Add a monthly routine checklist if you do regular bookkeeping

## Using with AI assistants

The `CLAUDE.md` file contains instructions for Claude or other AI assistants. Key rules it enforces:
- Never write actual secrets into repo files
- Don't guess — add unknowns instead
- Keep files synchronized when updating
- Distinguish verified facts from calculated/assumed values

Customize `CLAUDE.md` to fit your workflow.

---

**Remember:** This is a tool to help you stay organized. The actual decisions are yours, and you should verify everything with qualified professionals.
