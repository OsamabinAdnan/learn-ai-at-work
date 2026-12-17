# Check 4 Review: Harbourline's Balance

**Verification:** Harbourline's statement balance must equal Step 00 check 5 total because Harbourline paid nothing last week.

---

## Claude's review: leads to check yourself

### Step 00 Check 5 total

From step-00-readiness-check/NOTES.md (check 5, Spreadsheets):

> "Customer `C001` (Harbourline Hotels Group) has five open invoices, which add up to `10,211.79`."

**Step 00 total: 10,211.79**

---

### C001-harbourline.md statement total

From C001-harbourline.md (line 19-21):

**Total Overdue:** 10,211.79  
**Disputed Amount:** 0.00  
**Total Balance:** 10,211.79

**Statement total: 10,211.79**

---

### Invoice-by-invoice check

The statement lists 5 invoices (lines 13-17):
- INV-4141: 1,414.76
- INV-4161: 1,115.12
- INV-4193: 2,583.78
- INV-4207: 2,852.39
- INV-4238: 2,245.74

**Manual sum:** 1,414.76 + 1,115.12 + 2,583.78 + 2,852.39 + 2,245.74 = 10,211.79 ✓

---

## Result

**✓ MATCH** - Harbourline's statement balance (10,211.79) exactly equals your Step 00 check 5 total (10,211.79).

This confirms:
- The statement includes all 5 of Harbourline's open invoices
- No invoices were missed or doubled
- The amounts match the checked figures
- Harbourline paid nothing between Step 00 and Step 07, as expected

**No exceptions found.**
