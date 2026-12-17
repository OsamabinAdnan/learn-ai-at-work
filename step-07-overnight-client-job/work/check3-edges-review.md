# Check 3 Review: The Edges

**Files checked:**
- C004-brickyard.md (disputed invoice only)
- C005-morning-tide.md (under 7 days only)
- C025-fig-and-honey.md (mixed: one past 7 days, one under)

---

## Claude's review: leads to check yourself

### Edge 1: Customer with only disputed invoice (C004 Brickyard Bistro)

**Expected:** Statement shows invoice marked "In dispute", no reminder sent

**What the file shows:**
- INV-4199: 33 days overdue, marked "In dispute" ✓ (line 13)
- No draft reminder section ✓
- Total Overdue (undisputed): 0.00 ✓ (line 16)
- Disputed Amount: 1,084.06 ✓ (line 17)
- Fact-check lists policy 6.2 (no reminder for disputed) ✓ (line 33)

**Result:** ✓ **CORRECT** - Disputed invoice handled properly

---

### Edge 2: Customer with only under-7-days invoice (C005 Morning Tide Coffee)

**Expected:** Statement only, no reminder (under 7-day threshold)

**What the file shows:**
- INV-4237: 5 days overdue, status "Overdue" ✓ (line 13)
- No draft reminder section ✓
- Total Overdue: 202.72 ✓ (line 18)
- Fact-check explains "No reminder required" because 5 days is under 7 days (policy 5.1) ✓ (line 36)

**Result:** ✓ **CORRECT** - Under-7-days handled properly

---

### Edge 3: Customer with mixed ages (C025 Fig & Honey Patisserie)

**Expected:** 
- Statement shows both invoices (8 days and 2 days overdue)
- Reminder ONLY for the invoice past 7 days (INV-4234 at 8 days)
- INV-4245 (2 days) excluded from reminder but shown on statement

**What the file shows:**
- Statement shows both invoices ✓ (lines 13-14):
  - INV-4234: 8 days overdue
  - INV-4245: 2 days overdue
- Total overdue: 708.88 (sum of both) ✓ (line 17)
- Draft reminder mentions ONLY INV-4234 ✓ (line 34)
- INV-4245 NOT mentioned in reminder ✓
- Fact-check confirms INV-4245 excluded from reminder because under 7-day threshold ✓ (line 58)

**Result:** ✓ **CORRECT** - Mixed ages handled properly: older invoice gets reminder, newer one doesn't

---

## Summary

**All 3 edges are correct:**
- ✓ Disputed invoice: marked "in dispute", no reminder sent
- ✓ Under 7 days only: statement only, no reminder
- ✓ Mixed ages: reminder for 8-day invoice only, 2-day invoice on statement but not in reminder

**No exceptions found.** The brief's rules were followed correctly in all three edge cases.
