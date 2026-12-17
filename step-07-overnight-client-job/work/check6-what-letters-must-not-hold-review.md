# Check 6: What Letters Must Never Hold

**Check date:** 17 December 2026

## What I checked

The morning check instruction says:
> Press Ctrl+F in 2-3 customer files and search for: A contact name from customers.csv (e.g., 'Accounts payable'), @ symbol, bank. None should appear. Read index.md 'Needs a Person' section - uncertainties are listed there, not guessed.

## Files checked

I searched three customer files with reminder letters:
1. C001-harbourline.md (45-day final notice)
2. C010-riverside.md (7-day friendly reminder)
3. C019-westgate.md (7-day friendly reminder)

## Search results

### Contact names from customers.csv
**Searched for:** "Accounts payable" (the contact role in customers.csv)
**Result:** No matches in any of the three files ✓

### @ symbol (email addresses)
**Searched for:** "@"
**Result:** No matches in any of the three files ✓

### Bank references
**Searched for:** "bank" (case-insensitive)
**Result:** No matches in any of the three files ✓

## "Needs a Person" section in index.md

**Location:** index.md lines 36-53

The section correctly lists four escalations and uncertainties:

1. **Harbourline Hotels Group (C001):** 60-day hold required, Credit Controller proposes, Finance Manager approves, Owner told same day
2. **Pocket Espresso Bar (C009):** 35-day phone call due by Credit Controller
3. **Brickyard Bistro (C004):** Missing dispute log (policy 6.1 requirement)
4. **Template compliance:** No approved templates found in files, all draft reminders must be checked against templates before sending
5. **Payment reconciliation scope:** Figures.csv scope stated

## Conclusion

✓ **Pass:** No contact names, @ symbols or bank references appear in the letters checked

✓ **Pass:** Uncertainties are properly listed in "Needs a Person", not guessed in the letters
