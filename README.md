# accounting

Track your business, tax, and compliance state in a git repo. Works well with AI assistants like Claude.

## Important

**Keep your repo private.** Even without secrets, this repo will contain details about your financial life. Keep it to yourself.

**Keep secrets separate.** Never put EINs, SSNs, account numbers, or credentials in this repo. Reference them by variable name and store actual values elsewhere.

**This is not professional advice.** Consult licensed attorneys, CPAs, and financial advisors for real decisions. This is just a way to stay organized.

See [LICENSE](LICENSE) for full terms.

---

## Getting started

1. Fork or clone this repo (keep it private)
2. Update the template files with your information
3. Start with what you know; add unknowns as you discover them

For secrets, create a separate private location (local file, password manager, etc.) and reference values by variable name in this repo. The `secrets.template` file shows an example structure.

---

## Files

| File | Purpose |
|------|---------|
| [STATE.md](STATE.md) | Current facts |
| [ENTITIES.md](ENTITIES.md) | Legal entities and secret references |
| [PROJECTS.md](PROJECTS.md) | Projects and money flow |
| [DEADLINES.md](DEADLINES.md) | Recurring deadlines |
| [DECISIONS.md](DECISIONS.md) | Decision log with reasoning |
| [UNKNOWN.md](UNKNOWN.md) | Things you need to figure out |
| [NOTES.md](NOTES.md) | Scratchpad |
| [CLAUDE.md](CLAUDE.md) | Instructions for AI assistants |

---

## Other ways to use this

Some things you might add as your needs grow:

- **FILINGS-YYYY.md**: Track filing status for a specific tax year
- **RESOURCES.md**: Links to portals and tools you use
- **records/**: Memos, expense reports, supporting docs
- **Calculation helpers**: Scripts to aggregate data for tax prep (Python, spreadsheets, whatever works)
- **Monthly checklists**: Routines for bookkeeping review

---

## Using with AI

The `CLAUDE.md` file tells AI assistants how to work with this repo. The defaults are:
- Never put secrets in the repo
- Don't guess; add unknowns instead
- Keep files synchronized

Customize it to fit your workflow.
