<div align="right"><b>EN</b> · <a href="./README.uk.md">UA</a></div>

# OSINT Portfolio

Anonymized reports from my OSINT cases: company owner search, executive checks, candidate checks and counterparty due diligence. All data was collected from open sources only.

Reports are in Ukrainian. Each case starts with a short summary in English and has a PDF version in its folder.

## Cases

| # | Case | Task | Main methods |
| --- | --- | --- | --- |
| 01 | [Owner search](./cases/01-owner-search/) | Find the owner of a factory and a contact to reach him | Company registries, beneficiaries, public tenders, contact checks |
| 02 | [Executive check](./cases/02-executive-check/) | Confirm a branch director and test a namesake hypothesis | Registries, cross-checking sources, face search |
| 03 | [Candidate check](./cases/03-candidate-check/) | Check a job candidate by name, phones and e-mail | Caller ID apps, messengers, nickname search, social media analysis |
| 04 | [Counterparty due diligence](./cases/04-due-diligence/) | Check a company as a potential counterparty | Registry aggregators, financial statements, VAT and enforcement registries, court decisions |

## Methodology

### Confidence levels

Every fact in a report has one of these levels:

| Level | Meaning |
| --- | --- |
| **Confirmed** | Two or more independent sources, or an official registry |
| **Probable** | One source, or several indirect signs that agree |
| **Assumption** | A logical conclusion without direct proof |
| **Not confirmed** | Checked, but no proof was found |

### Report structure

1. Summary
2. Task and scope
3. Results (table with sources and confidence levels)
4. What was not done and why
5. Risk assessment
6. Conclusion and recommendations
7. Appendices: steps and sources, details

### OPSEC

- Separate research accounts, never personal ones.
- No contact with the person being checked.
- File metadata is removed before sharing.

## How the reports are anonymized

- Names of people and companies are replaced with labels: *Person No. 7*, *Organization No. 12*.
- Company codes, addresses, phone numbers and links to sources are removed.
- Details that could identify a case (industry, region, unique facts) are generalized.

## Tools

- [bases-relations-graph](https://github.com/Pigon1/bases-relations-graph): my Obsidian plugin for mapping links between people and companies.

---

© Oleksandr Kovalenko. All rights reserved. Please do not copy these reports without permission.
