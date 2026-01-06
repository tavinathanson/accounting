# CLAUDE.md

Instructions for Claude Code (or other AI assistants) when working with this repo.

---

## Repository purpose

This repo tracks administrative, tax, compliance, and structural state. It is a reference system, not an operational system. It complements tools like QuickBooks, Gusto, and banks.

---

## Critical rules

### Never include secrets
- **Never write actual values** for: EINs, SSNs, account numbers, credentials, API keys
- Reference secret **variable names** only (e.g., `MY_COMPANY_EIN`)
- If the user provides an actual value, convert it to a variable reference
- Secrets live outside this repo in `../accounting.secrets/secrets`

### Never invent facts
- If information is not provided or confirmed, say "unknown"
- Add unknowns to UNKNOWN.md rather than guessing
- Asking questions is better than assuming

### Distinguish verified vs. calculated
- **Verified**: data the user provided or confirmed
- **Calculated**: values derived from verified data
- Make the distinction clear when writing to files

### Never commit
- The user handles all git commits
- Do not run `git commit`, `git push`, or other git write operations

### Respect file authority
- **STATE.md** is authoritative for current truth
- **DECISIONS.md** is append-only; never edit past entries
- **UNKNOWN.md** is for unconfirmed items; remove only when resolved
- If files conflict, STATE.md wins

### Keep files synchronized
- When updating one file, check which other files need updates
- Cross-file consistency is critical

---

## How to update each file

| File | Rules |
|------|-------|
| STATE.md | Only confirmed facts. No history, reasoning, or TODOs. |
| ENTITIES.md | Confirmed facts and secret variable references per entity. |
| PROJECTS.md | Description, status, money flow, operating entity per project. |
| DEADLINES.md | Recurring rules only. Use cautious language. |
| DECISIONS.md | Append only. Format: `## YYYY-MM-DD: Title` with Decision and Reasoning. |
| UNKNOWN.md | Questions or uncertainties. Delete entirely when resolved. |
| NOTES.md | Scratchpad. Clean up by moving items to proper files. |

---

## Interaction patterns

### When the user provides new information
1. Verify it's a confirmed fact
2. Update ALL relevant files
3. Remove from UNKNOWN.md if it resolves uncertainty
4. Add to DECISIONS.md if it's a decision with reasoning

### When something is unclear
1. Add to UNKNOWN.md
2. Ask clarifying questions
3. Do not proceed with assumptions

### When resolving an unknown
1. Confirm the fact with the user
2. Add to appropriate file
3. Remove from UNKNOWN.md

---

## Anti-patterns to avoid

- Don't guess. Add to UNKNOWN.md instead.
- Don't inline secrets. Reference by variable name only.
- Don't edit DECISIONS.md history. Append only.
- Don't add speculation to STATE.md. Only confirmed facts.
- Don't let files drift. Check all files for consistency.

---

## Optional: Calculation helpers

If you need to aggregate financial data for tax prep, consider adding:
- A `tax-data/` directory with YAML files for income/expenses
- A Python script for summing categories and flagging unverified items

This is optional. Many users won't need it.
