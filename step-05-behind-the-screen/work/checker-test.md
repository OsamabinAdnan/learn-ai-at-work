# Work-checker test report: planted.md

**Checked:** step-05-behind-the-screen/work/planted.md
**Against:** step-04-three-deliverables/work/claude/figures.csv
**Date:** 2026-12-15
**Purpose:** Test the checker by finding two planted mistakes

## Control totals

**From planted.md:**
- Invoices listed: 12
- Total amount: 14,950.00

**From figures.csv (7+ days overdue, not disputed):**
- Expected invoices: 12
- Expected total: 14,795.91

**Difference:** Total is 154.09 higher than expected

## Exceptions found

### Exception 1: Days overdue mismatch
- **Invoice:** INV-4217 (Seven Bridges Hostel)
- **planted.md shows:** 25 days overdue
- **figures.csv shows:** 19 days overdue
- **Issue:** Days overdue is incorrect by +6 days

### Exception 2: Control total mismatch
- **planted.md shows:** Total amount 14,950.00
- **figures.csv shows:** Total amount 14,795.91
- **Issue:** Total is overstated by 154.09

## Summary

**Planted mistakes found:** 2 of 2
- Days overdue changed on INV-4217
- Control total changed in summary

The test passes: both planted mistakes were detected.
