# Check 2 Review: Stage Comparison with Step 05

**Checker used:** Manual comparison (stages use different naming conventions)  
**Compared:** step-07-overnight-client-job/work/statement-pack/index.md Table 2 with step-05-behind-the-screen/work/reminder-list-run-1.md

---

## Claude's review: leads to check yourself

### Stage mapping

Step 05 uses full stage names; the index uses shortened forms. The mapping is:
- **Over 60 days** (step 05) = **60-day** (index)
- **45 days** (step 05) = **45-day** (index) 
- **35 days** (step 05) = **35-day** (index)
- **21 days** (step 05) = **21-day** (index)
- **7 days** (step 05) = **7-day** (index)
- **under 7** (index) = excluded from step 05 reminder list

### Invoice-by-invoice comparison

**From step 05 reminder list (12 invoices that reach 7+ days):**

| Invoice | Customer | Step 05 Stage | Index Stage | Match? |
|---------|----------|---------------|-------------|--------|
| INV-4141 | Harbourline | Over 60 days | 60-day | ✓ |
| INV-4161 | Harbourline | 45 days | 60-day | ⚠️ CHANGED |
| INV-4193 | Harbourline | 35 days | 31-60 | ⚠️ CHANGED |
| INV-4196 | Pocket Espresso | 35 days | 35-day | ✓ |
| INV-4207 | Harbourline | 21 days | 21-day | ✓ |
| INV-4206 | Pocket Espresso | 29 days | 21-day | ✓ |
| INV-4217 | Seven Bridges | 7 days | 7-day | ✓ |
| INV-4220 | Riverside | 7 days | 7-day | ✓ |
| INV-4221 | Maple Court | 7 days | 7-day | ✓ |
| INV-4224 | Westgate | 7 days | 7-day | ✓ |
| INV-4231 | Westgate | 7 days | 7-day | ✓ |
| INV-4234 | Fig & Honey | 7 days | 7-day | ✓ |

**Invoices under 7 days (not on step 05 list, correctly shown in index as "under 7"):**
- INV-4237 (Morning Tide, 5 days) - correctly marked "under 7" in index ✓
- INV-4238 (Harbourline, 5 days) - correctly marked "under 7" in index ✓
- INV-4245 (Fig & Honey, 2 days) - correctly marked "under 7, 2 days" in index ✓

**Disputed invoice (not on step 05 list):**
- INV-4199 (Brickyard, disputed, 33 days) - correctly excluded from reminders ✓

### Exceptions to look into

**1. INV-4161 (Harbourline): Stage changed from "45 days" to "60-day"**

Step 05 (line 13): 58 days overdue → 45-day stage  
Index: Shows as "60-day"

**Where to look:** INV-4161 was 58 days overdue in step 05. At 58 days it reached the 45-day stage. The index now shows it at "60-day" stage. This is **WRONG** - 58 days hasn't reached 60 days yet. Check index.md Table 2, C001 Harbourline row.

**2. INV-4193 (Harbourline): Stage shown as age band "31-60" instead of stage "35-day"**

Step 05 (line 14): 38 days overdue → 35-day stage  
Index: Shows as "31-60"

**Where to look:** "31-60" is an age band, not a reminder stage. The brief asked for "each overdue invoice's stage" (brief line 37, Format section). Check index.md Table 2, C001 Harbourline row - INV-4193 should show "35-day", not "31-60".

### Summary

**10 of 12 invoices** have correct stages. **2 errors found:**
- INV-4161: wrong stage (60-day should be 45-day)
- INV-4193: age band instead of stage (31-60 should be 35-day)

---

## Your decision

Correct the index.md Table 2, C001 Harbourline row:
- Change INV-4161 from "60-day" to "45-day"
- Change INV-4193 from "31-60" to "35-day"

Then log this check with the corrections made.
