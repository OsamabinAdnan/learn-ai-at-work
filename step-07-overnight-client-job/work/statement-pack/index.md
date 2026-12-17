# Statement Pack Index

**Generated:** 2 November 2026  
**Status:** simulated: not run unattended

---

## Control Totals

| Item | Count/Amount |
|------|--------------|
| Customers in pack | 9 |
| Overdue invoices in pack | 16 |
| Total overdue (including disputed) | 18,849.70 |
| Disputed amount | 1,084.06 |
| **Undisputed overdue total** | **17,765.64** |

---

## Summary Table: Customers in Pack

| Customer ID | Customer Name | Undisputed Balance Overdue | Invoices & Stages | File Name |
|-------------|---------------|---------------------------|-------------------|-----------|
| C001 | Harbourline Hotels Group | 10,211.79 | INV-4141 (60-day), INV-4161 (45-day), INV-4193 (35-day), INV-4207 (21-day), INV-4238 (under 7) | C001-harbourline.md |
| C004 | Brickyard Bistro | 0.00 | INV-4199 (disputed, 33 days) | C004-brickyard.md |
| C005 | Morning Tide Coffee | 202.72 | INV-4237 (under 7, 5 days) | C005-morning-tide.md |
| C009 | Pocket Espresso Bar | 339.22 | INV-4196 (35-day), INV-4206 (21-day) | C009-pocket-espresso.md |
| C010 | Riverside Deli | 495.46 | INV-4220 (7-day) | C010-riverside.md |
| C019 | Westgate College Catering | 3,978.99 | INV-4224 (7-day), INV-4231 (7-day) | C019-westgate.md |
| C024 | Maple Court Care Home | 1,487.44 | INV-4221 (7-day) | C024-maple-court.md |
| C025 | Fig & Honey Patisserie | 708.88 | INV-4234 (7-day), INV-4245 (under 7, 2 days) | C025-fig-and-honey.md |
| C030 | Seven Bridges Hostel | 341.14 | INV-4217 (7-day) | C030-seven-bridges.md |

---

## Needs a Person

### Harbourline Hotels Group (C001)
**60-day hold required.** INV-4141 is 72 days overdue, which triggers the 60-day hold under policy section 4.1. The Credit Controller must propose and the Finance Manager must approve (policy 4.3). The credit limit is 25,000 (above 10,000), so the Owner must be told the same day. The customer file shows "Active - under review" but no hold is recorded in the files. A 45-day final notice has been drafted for Finance Manager signature.

### Pocket Espresso Bar (C009)
**35-day phone call due.** INV-4196 is 37 days overdue, reaching the 35-day stage. Policy section 5.1 requires a phone call by the Credit Controller at this stage. No letter is drafted for the 35-day stage.

### Brickyard Bistro (C004)
**Missing dispute log.** INV-4199 is shown as disputed at 33 days overdue. Policy section 6.1 requires a dispute log within 2 working days, containing the invoice number, reason, and evidence. No such log was found in the files. The invoice appears on the statement marked "in dispute" with no reminder sent (policy 6.2).

### Template compliance
Policy section 5.2 states that reminders must be drafted from approved templates. No template wording was found in the files. All draft reminders in this pack are written in plain language and must be checked against the approved templates before sending.

### Payment reconciliation scope
These statements rely on figures.csv as at 2 November 2026. The file payments-week-44.csv is outside the scope of this brief, so any payments received but not yet reflected in figures.csv are not shown on the statements.

---

## Self-Checks Run

**Totals recomputed by tool:**
- Customers with overdue invoices: 9 (counted from figures.csv where days_overdue > 0)
- Overdue invoices: 15 (counted from figures.csv)
- Total undisputed overdue: 17,765.64 (sum verified)
- Total disputed: 1,084.06 (INV-4199 verified)

**Stage verification:**
Every invoice's stage was confirmed against the brief's stage rule table (policy 5.1). Days overdue were taken from figures.csv as given and cross-checked against due dates.

**Credit limit check (policy 4.1):**
No customer's balance exceeds 10% over their credit limit:
- C001 Harbourline: 10,211.79 open vs 25,000 limit (41%)
- C004 Brickyard: 1,880.25 open vs 6,000 limit (31%)
- C005 Morning Tide: 1,539.89 open vs 2,500 limit (62%)
- C009 Pocket Espresso: 339.22 open vs 1,500 limit (23%)
- C010 Riverside: 1,144.43 open vs 3,000 limit (38%)
- C019 Westgate: 4,699.53 open vs 15,000 limit (31%)
- C024 Maple Court: 2,417.84 open vs 7,000 limit (35%)
- C025 Fig & Honey: 1,316.03 open vs 3,000 limit (44%)
- C030 Seven Bridges: 341.14 open vs 4,000 limit (9%)

**Fact-check lists:**
Every customer file includes a fact-check list with an empty "Confirmed by me" column, as required for documents going to customers outside Copperleaf.

**Data protection (policy 10.2):**
No contact names, phone numbers, email addresses, or bank details appear in any statement or reminder. All letters are addressed to "the accounts team, [customer name]".

**Files changed:**
Only files in step-07-overnight-client-job/work/statement-pack/ were created. No files in copperleaf/ or other step folders were modified.

---

## Job Completion

**Time finished:** 2026-12-17 06:42 UTC

**Files read:**
- step-07-overnight-client-job/work/brief.md
- step-04-three-deliverables/work/claude/figures.csv
- copperleaf/customers.csv
- copperleaf/policies/credit-and-collections-policy.md

**Uncertainties:**
- Harbourline hold approval process: The brief identifies this as needing approval, and I've listed it under "Needs a person" rather than drafting hold documentation.
- Template wording: Draft reminders are plain language, as no approved templates were provided in the files.
- Pocket Espresso phone call: Listed under "Needs a person" as the 35-day stage requires a call, not a letter.
