# Checker report: figures in step-06-second-opinion/work/bank-summary.md

Made by `the work-checker skill (scripts/check.py)` on 2026-12-16 05:04. It is a fixed set of rules, with no AI in it: the same files always give the same report. Don't edit this file; run the checker again instead.

**Inputs:** document: `step-06-second-opinion/work/bank-summary.md`; checked against: `step-04-three-deliverables/work/claude/figures.csv`

## Exceptions to look into (2)

- [ ] 10,211.79 in the document doesn't match any figure, total or group total in the checked files
- [ ] 40.85 in the document doesn't match any figure, total or group total in the checked files

## Results

| Figure in the document | Where it comes from |
| --- | --- |
| 36,878.25 | the total of `amount_open` in `step-04-three-deliverables/work/claude/figures.csv` |
| 17,765.64 | the total of `amount_open` where `age_band` is 1-30, 31-60, 61-90 in `step-04-three-deliverables/work/claude/figures.csv` |
| 18,028.55 | the total of `amount_open` where `age_band` is Not yet due in `step-04-three-deliverables/work/claude/figures.csv` |
| 1,084.06 | a value in the `amount_open` column of `step-04-three-deliverables/work/claude/figures.csv` |
| 12,441.91 | the total of `amount_open` where `age_band` is 1-30 in `step-04-three-deliverables/work/claude/figures.csv` |
| 3,908.97 | the total of `amount_open` where `age_band` is 31-60 in `step-04-three-deliverables/work/claude/figures.csv` |
| 1,414.76 | a value in the `amount_open` column of `step-04-three-deliverables/work/claude/figures.csv` |
| 10,211.79 | **not found in the checked files** |
| 40.85 | **not found in the checked files** |
| 1,115.12 | a value in the `amount_open` column of `step-04-three-deliverables/work/claude/figures.csv` |
| 2,583.78 | a value in the `amount_open` column of `step-04-three-deliverables/work/claude/figures.csv` |
| 2,852.39 | a value in the `amount_open` column of `step-04-three-deliverables/work/claude/figures.csv` |
| 2,245.74 | a value in the `amount_open` column of `step-04-three-deliverables/work/claude/figures.csv` |

## Files read

Verification details so you can confirm the checker read your exact file:

- `step-04-three-deliverables/work/claude/figures.csv`: 
  - **3,155 bytes** (file size - quick check the right file was read)
  - **41 lines** (complete row count including header - confirms all data was processed)
  - **sha256 ea17b6442205** (cryptographic fingerprint of this exact version - proves which file was checked and when; changes if the file is modified)

**Seal: 4eaeee9159a3ab85** (cryptographic seal of this report - lets `stepcheck` confirm this report hasn't been edited after the checker created it; recalculated from the report's content to detect tampering)

---

## Review of exceptions

**Exception 1: 10,211.79**

This is Harbourline Hotels Group's total amount owed. It's the sum of their five invoices listed in the "Largest single exposure" table. The checker can't find it because it's a customer total (computed by summing multiple rows where customer is "Harbourline Hotels Group"), not a single figure in figures.csv.

**Where it comes from:** Sum of rows 2, 3, 4, 7, and 15 in figures.csv (the five Harbourline invoices: 1,414.76 + 1,115.12 + 2,583.78 + 2,852.39 + 2,245.74 = 10,211.79)

**Lead:** Verify this customer total by filtering figures.csv for Harbourline Hotels Group and summing their amount_open values.

---

**Exception 2: 40.85**

This is the percentage of Harbourline's credit limit being used (10,211.79 ÷ 25,000 = 40.85%). The checker can't find it because:
1. It's a calculated percentage, not a raw figure
2. It comes from two sources: the customer total from figures.csv and the credit limit from customers.csv

**Where it comes from:** Harbourline's total (10,211.79) divided by their credit limit from customers.csv row 2 (25,000), expressed as a percentage.

**Lead:** Verify the credit limit in customers.csv row 2 for customer C001 (Harbourline Hotels Group), then confirm the calculation: 10,211.79 ÷ 25,000 × 100 = 40.85%.
