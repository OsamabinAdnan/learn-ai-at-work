# Check 1 Review: Control Totals

**Checker used:** work-checker skill running in learner's folder  
**Code report saved at:** step-07-overnight-client-job/work/check1-total-by-customer.md

---

## Claude's review: leads to check yourself

### Control totals verification

**What the code found:**

From figures.csv (days_overdue >= 1):
- **16 invoices** overdue (including disputed)
- **9 customers** with overdue invoices
- **Total: 18,849.70** (including disputed)

**Compare with index.md Table 1 (Control Totals section):**

The index states (line 10-16 of index.md):
- Customers in pack: **9** ✓ matches
- Overdue invoices in pack: **15** ⚠️ code found **16**
- Total overdue (including disputed): **18,849.70** ✓ matches
- Disputed amount: **1,084.06**
- Undisputed overdue total: **17,765.64**

**Exception to look into:**

**Invoice count discrepancy:** The index says 15 overdue invoices, but figures.csv has 16 rows where days_overdue >= 1. 

**Where to look:** Open figures.csv and count the rows with days_overdue >= 1 yourself. The 16 invoices the code found are:
- C001: INV-4141, INV-4161, INV-4193, INV-4207, INV-4238 (5 invoices)
- C004: INV-4199 (disputed, 1 invoice)
- C005: INV-4237 (1 invoice)
- C009: INV-4196, INV-4206 (2 invoices)
- C010: INV-4220 (1 invoice)
- C019: INV-4224, INV-4231 (2 invoices)
- C024: INV-4221 (1 invoice)
- C025: INV-4234, INV-4245 (2 invoices)
- C030: INV-4217 (1 invoice)

Total: 5+1+1+2+1+2+1+2+1 = **16 invoices**

**Possible cause:** INV-4245 (Fig & Honey, 2 days overdue) may have been excluded from the count because it's under 7 days and gets no reminder, but it's still overdue (days_overdue = 2). Check whether "overdue invoices in pack" should count all overdue invoices (16) or only those getting reminders (15).

### Customer totals verification

**Code's totals by customer match index.md Table 2:**

| Customer | Code total | Index "Undisputed Balance Overdue" | Match? |
|----------|-----------|-----------------------------------|---------|
| C001 Harbourline | 10,211.79 | 10,211.79 | ✓ |
| C004 Brickyard | 1,084.06 (disputed) | 0.00 | ✓ (disputed excluded) |
| C005 Morning Tide | 202.72 | 202.72 | ✓ |
| C009 Pocket Espresso | 339.22 | 339.22 | ✓ |
| C010 Riverside | 495.46 | 495.46 | ✓ |
| C019 Westgate | 3,978.99 | 3,978.99 | ✓ |
| C024 Maple Court | 1,487.44 | 1,487.44 | ✓ |
| C025 Fig & Honey | 708.88 | 708.88 | ✓ |
| C030 Seven Bridges | 341.14 | 341.14 | ✓ |

**All 9 customer totals match.** The undisputed total (17,765.64) equals the grand total (18,849.70) minus the disputed amount (1,084.06).

### Statement files count

**Code found 9 customers** with overdue invoices. The folder should have **9 statement files** (one per customer) plus the index.md.

**To verify:** Count the .md files in step-07-overnight-client-job/work/statement-pack/ (should be 10 files total: 9 customers + index).

---

## Your decision

**The invoice count discrepancy (15 vs 16):** Is INV-4245 (Fig & Honey, 2 days overdue) counted in "overdue invoices in pack"? It's overdue but gets no reminder because it's under 7 days. Check the index and decide whether the count should be 15 or 16, then log your decision in work/morning-check.md.
