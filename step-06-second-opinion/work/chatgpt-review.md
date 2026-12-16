# Independent Review of Bank Summary

Independent review made in Claude Code as a fresh reviewer session.

## 1. Missing credit limit information

**Quote:** "Credit limits are not part of this summary, so it does not say whether that applies."

**What's wrong:** The goal document explicitly lists `copperleaf/customers.csv` as a source for credit limits. Harbourline Hotels Group has a credit limit of **25,000** (customers.csv row 2), and the balance of **10,211.79** uses **40.85%** of that limit. The bank needs this context to assess risk.

Additionally, since Harbourline's limit is above 10,000, the Owner notification requirement from section 4.3 definitely applies—the summary shouldn't say it cannot tell.

**Certainty:** High. This is verifiable in customers.csv.

**Decision:** accepted — Checked customers.csv row 2: Harbourline Hotels Group (C001) has credit_limit of 25000. The calculation 10211.79 ÷ 25000 = 40.85% is correct. Goal criterion 2 grade 3 requires stating "the limit and the share of it used." This information is available and required but missing from the summary.

---

## 2. Sources line incomplete

**Quote:** "Sources: step-04-three-deliverables/work/claude/figures.csv; copperleaf/policies/credit-and-collections-policy.md (version 4.0)."

**What's wrong:** The summary discusses the policy condition "If the customer's credit limit is above 10,000" but doesn't list `copperleaf/customers.csv` in the sources, even though the goal document requires it as a source for credit limits.

**Certainty:** High. The goal explicitly names customers.csv as a source.

**Decision:** accepted — Goal.md section "Sources" lists customers.csv for credit limits. If the summary adds Harbourline's credit limit (point 1 above), customers.csv must be added to the Sources line.

---

## 3. Harbourline section could mislead the bank

**Quote:** "If the customer's credit limit is above 10,000, the Owner is told the same day. Credit limits are not part of this summary, so it does not say whether that applies."

**What's wrong:** This creates unnecessary uncertainty for the bank reader. Harbourline's limit is 25,000 (well above 10,000), so the Owner-notification requirement unambiguously applies. The summary should state this clearly rather than leaving it open.

**Certainty:** High. This is a logical consequence of the available data.

**Decision:** accepted — Harbourline's credit limit is 25,000 (customers.csv row 2), which is above 10,000, so policy section 4.3 applies: "For a customer whose limit is above 10,000, the Owner is told the same day." The current wording creates uncertainty when the answer is knowable. This should state clearly that the Owner-notification condition applies.

---

## 4. All numerical figures verified

I verified all amounts, invoice counts, and row references against figures.csv. Every figure is accurate:
- Total owed: **36,878.25** ✓
- Overdue undisputed: **17,765.64** ✓  
- Age bands sum correctly ✓
- Harbourline's five invoices total **10,211.79** ✓
- All row references are correct ✓

**Certainty:** High. All figures reconcile.

**Decision:** checked, not a problem — This is confirmation that the figures are correct, not an issue to fix.

---

## 5. Policy statements verified

All policy claims trace correctly to version 4.0:
- 30-day terms (section 2.1) ✓
- Reminder schedule (section 5.1) ✓
- Hold triggers (section 4.1) ✓
- Decision roles (section 4.3) ✓
- Disputed invoice treatment (section 6.2) ✓

**Certainty:** High. No superseded rules used.

**Decision:** checked, not a problem — This is confirmation that policy references are correct, not an issue to fix.

---

## 6. Dispute reason correctly stated as unavailable

**Quote:** "The reason for the dispute is not recorded in the figures used for this summary."

**What's right:** This is accurate—figures.csv row 41 shows only "Disputed" with no reason given.

**Certainty:** High. This is a correct limitation statement.

**Decision:** checked, not a problem — Verified figures.csv row 41 shows INV-4199 with age_band "Disputed" but no reason column or note. The summary correctly states this limitation.

---

## Summary

The numerical work is solid and well-referenced. The main weakness is omitting Harbourline's credit limit and usage percentage, which the goal requires and the bank needs to assess exposure risk. Adding that one fact would significantly strengthen the summary.

**Three points accepted for action.**
