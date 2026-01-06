# ENTITIES

Legal and tax identities. For each entity: confirmed facts and referenced secrets (variable names only).

See UNKNOWN.md for open questions.

---

## Example Company LLC

### Confirmed facts
- [State] LLC, incorporated [Year]
- Entity type for tax purposes: [LLC / S-corp / etc.]
- One owner / Multiple owners
- Business checking via [Bank]
- [Any other confirmed facts]

### Referenced secrets
| Variable | Description |
|----------|-------------|
| `EXAMPLE_EIN` | Federal Employer Identification Number |
| `EXAMPLE_STATE_ID` | State entity ID |
| `EXAMPLE_BANK_ACCOUNT` | Business checking account number |

---

## My sole proprietorship

### Confirmed facts
- Operates under personal SSN (no separate EIN)
- Used for: [activities]
- Uses personal accounts (no dedicated business accounts)

### Referenced secrets
| Variable | Description |
|----------|-------------|
| `PERSONAL_SSN` | Social Security Number (never stored in repo) |

---

<!-- Add more entities as needed -->

*See UNKNOWN.md for open questions about all entities.*
