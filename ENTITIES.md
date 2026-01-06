# ENTITIES

Legal and tax identities. For each entity: confirmed facts and referenced secrets (variable names only).

See UNKNOWN.md for open questions.

---

## [Your Company]

### Confirmed facts
- [State] LLC, incorporated [Year]
- Entity type for tax purposes: [LLC / S-corp / etc.]
- [Any other confirmed facts]

### Referenced secrets
| Variable | Description |
|----------|-------------|
| `COMPANY_EIN` | Federal Employer Identification Number |
| `COMPANY_STATE_ID` | State entity ID |
| `COMPANY_BANK_ACCOUNT` | Business checking account number |

---

## Sole proprietorship (if applicable)

### Confirmed facts
- Operates under: [SSN or EIN]
- Used for: [activities]

### Referenced secrets
| Variable | Description |
|----------|-------------|
| `PERSONAL_SSN` | Social Security Number (never stored in repo) |

---

<!-- Add more entities as needed -->

*See UNKNOWN.md for open questions about all entities.*
