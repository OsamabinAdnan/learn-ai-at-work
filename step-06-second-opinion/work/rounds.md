# Review rounds

## Round 1

### Figure check

All figures that can be checked against `step-04-three-deliverables/work/claude/figures.csv` agree with it:

- **Total owed:** 40 open invoices and **36,878.25**.
- **Not yet due:** 24 invoices and **18,028.55**.
- **Overdue, undisputed:** 15 invoices and **17,765.64**; the age bands are **12,441.91** (1–30), **3,908.97** (31–60) and **1,414.76** (61–90), which add to **17,765.64**.
- **Disputed:** `INV-4199`, Brickyard Bistro, **1,084.06**, 33 days overdue.
- **Largest exposure:** Harbourline Hotels Group has five open invoices totalling **10,211.79**: 1,414.76 + 1,115.12 + 2,583.78 + 2,852.39 + 2,245.74. The invoice amounts and days overdue in the summary all match the checked figures.

### Grades

| Criterion | Grade | Evidence and reason |
| --- | --- | --- |
| 1. Totals and age bands | **2 — meets** | The summary earns the base grade with: “**Customers owe Copperleaf Supply 36,878.25 across 40 open invoices. Of this, 17,765.64 is overdue and undisputed.**” Its reconciliation table states all three required parts, and the figures match the checked file. It does not reach 3 because the criterion requires the dispute reason, while it says: “**The reason for the dispute is not recorded in the figures used for this summary.**” |
| 2. Largest single exposure | **2 — meets** | “**Harbourline Hotels Group owes 10,211.79 in total, across five open invoices.**” is correct and the five listed invoices reconcile to that total. It does not reach 3 because it does not state Harbourline’s credit limit or the share used; instead it says: “**Credit limits are not part of this summary.**” |
| 3. What the policy does about late accounts | **3 — exceeds** | The summary accurately gives the reminder schedule and hold trigger: “**a friendly email at 7 days; a second reminder … at 21 days; a phone call at 35 days; a final notice … at 45 days; and a hold at 60 days.**” It also correctly distinguishes a triggered hold from an approved one: “**The figures used here do not record an approved hold, so this summary does not state that the account is on hold.**” It includes the disputed-invoice rule and the required roles and Owner notification. |
| 4. True to the sources and the date | **2 — meets** | The date is clear — “**As at Monday 2 November 2026**” — and the summary names its sources: “**Sources: step-04-three-deliverables/work/claude/figures.csv; copperleaf/policies/credit-and-collections-policy.md (version 4.0).**” The figures, date and policy claims trace to the named files, with no confidential contacts or bank details. It does not reach 3 because the figures do not carry a row-level reference that would let a reader trace each one directly. |
| 5. Plain writing for an outside reader | **2 — meets** | It is concise, contains no bootcamp or Worker language, and explains the material exceptions, including: “**Harbourline Hotels Group meets the first condition … so the hold rule is triggered.**” It does not reach 3 because the policy action starts only in the later “What the credit policy does about late accounts” section; the criterion requires the policy action, along with the totals, bands and largest exposure, in the first half of the page. |

### The three changes that would improve it most

1. **Add Harbourline’s credit position.** State the 25,000 credit limit from `copperleaf/customers.csv` and that 10,211.79 uses 40.85% of it. This would raise criterion 2 to 3.
2. **Make figure tracing quicker.** Add concise references beside each table or figure group, including the relevant rows in `figures.csv`; retain the existing policy-section references. This would raise criterion 4 to 3.
3. **Move the actionable hold conclusion earlier.** Put a short statement near the headline or largest-exposure section that Harbourline has an invoice over 60 days overdue, so the hold rule is triggered but no approval is recorded. This would make the bank’s next action visible in the first half and could raise criterion 5 to 3.

## Round 2

### Figure check

The revised summary still agrees with `step-04-three-deliverables/work/claude/figures.csv`. The stated total owed (**36,878.25**, 40 invoices), not-yet-due amount (**18,028.55**, 24 invoices), undisputed overdue amount (**17,765.64**, 15 invoices), disputed invoice (**INV-4199**, **1,084.06**, 33 days overdue), age bands, and all five Harbourline invoice amounts and days overdue match the cited rows. The five Harbourline amounts still add to **10,211.79**.

### Grades

| Criterion | Grade | Evidence and reason |
| --- | --- | --- |
| 1. Totals and age bands | **2 — meets** | The complete reconciliation is still accurate and traceable: the table gives “**Not yet due … 18,028.55**”, “**Overdue, undisputed … 17,765.64**”, “**Overdue, disputed … 1,084.06**”, and “**Total owed … 36,878.25**.” It remains a 2, rather than a 3, because the required reason for the dispute is not given: “**The reason for the dispute is not recorded in the figures used for this summary.**” |
| 2. Largest single exposure | **2 — meets** | “**Harbourline Hotels Group owes 10,211.79 in total, across five open invoices.**” remains correct and the invoice table provides row-level support. It does not reach 3: no credit limit or share of its limit is stated. The text says, “**Credit limits are not part of this summary, so it does not say whether that applies.**” |
| 3. What the policy does about late accounts | **3 — exceeds** | It gives the correct schedule and hold rule, and clearly distinguishes trigger from approval: “**INV-4141 is more than 60 days overdue, so the policy's hold rule is triggered. The records used here show no approved hold.**” It also correctly states the disputed-invoice treatment and the proposal, approval and Owner-notification roles. |
| 4. True to the sources and the date | **3 — exceeds** | The summary now provides checkable row references alongside each numerical group, for example “**Overdue, undisputed … figures.csv rows 2–16**” and each Harbourline invoice’s individual row. Policy claims cite their sections, such as “**section 4.1**” and “**section 6.2**”; the as-of date remains explicit. No confidential contact or bank details appear. |
| 5. Plain writing for an outside reader | **3 — exceeds** | The action a bank needs appears in the first half under the largest exposure: “**INV-4141 is more than 60 days overdue, so the policy's hold rule is triggered. The records used here show no approved hold.**” The first half also contains the total, age bands and largest exposure. The language remains concise, external-reader friendly and free of internal bootcamp terminology. |

### What changed since Round 1

- The writer added `figures.csv` row references to the reconciliation, age-band and invoice tables. This raises criterion 4 from **2** to **3**.
- The writer moved the hold-triggered/no-approved-hold conclusion into the largest-exposure section. This raises criterion 5 from **2** to **3**.
- Criterion 2 remains **2** because the summary still omits Harbourline’s **25,000** credit limit and the proportion used. Criterion 1 remains **2** because the source figures do not state a dispute reason.

**New grades: 2, 2, 3, 3, 3.**

### Three changes that would improve the summary further

1. **Add the credit-limit comparison for the largest exposure.** State that Harbourline’s credit limit is **25,000** (`copperleaf/customers.csv`, row 2) and that its **10,211.79** balance uses **40.85%** of that limit. This is the one remaining change that can raise a grade: criterion 2 would move from **2** to **3**.
2. **Remove the duplicate hold explanation in the later policy section.** The conclusion is now stated clearly under “Largest single exposure”: “**the policy's hold rule is triggered. The records used here show no approved hold.**” Keep that actionable conclusion there, then shorten the later Harbourline policy bullet to the decision roles and Owner-notification condition. This makes the one-page bank summary tighter without changing any fact.
3. **Do not invent a dispute reason; record the source limitation for Rosa.** Criterion 1 cannot reach 3 from the permitted source figures, because they identify `INV-4199` as disputed but do not give a reason. Before a final external use, Rosa should either supply an approved dispute record that states the reason or accept the current accurate limitation. The summary should not add a reason without that source.

## Round 3

### Figure check

The figures remain accurate against `step-04-three-deliverables/work/claude/figures.csv`: **36,878.25** across 40 invoices; **18,028.55** not yet due; **17,765.64** overdue and undisputed; disputed `INV-4199` at **1,084.06** and 33 days overdue; and the three overdue bands. Harbourline’s five listed invoices still total **10,211.79**, and their amounts, ages and cited rows agree with the checked figures.

### Grades

| Criterion | Grade | Evidence and reason |
| --- | --- | --- |
| 1. Totals and age bands | **2 — meets** | The summary correctly reconciles “**Not yet due … 18,028.55**”, “**Overdue, undisputed … 17,765.64**”, “**Overdue, disputed … 1,084.06**”, and “**Total owed … 36,878.25**”, with the disputed invoice shown separately. It cannot reach 3 because the reason required at that level is still unavailable: “**The reason for the dispute is not recorded in the figures used for this summary.**” |
| 2. Largest single exposure | **2 — meets** | The statement “**Harbourline Hotels Group owes 10,211.79 in total, across five open invoices**” is supported by the five rows in its invoice table. It remains a 2 because criterion 3 requires the customer’s credit limit and the share used; the summary still says, “**Credit limits are not part of this summary.**” |
| 3. What the policy does about late accounts | **3 — exceeds** | It correctly gives the reminder schedule, hold rule, disputed-invoice treatment, decision roles and Owner-notification condition. Crucially, it does not claim an approval that the files do not show: “**the policy's hold rule is triggered. The records used here show no approved hold.**” |
| 4. True to the sources and the date | **3 — exceeds** | The summary retains its as-of date, table-level and invoice-level `figures.csv` row references, and policy-section citations, for example “**section 4.1**” and “**section 6.2**.” No confidential contact, phone or bank detail appears. |
| 5. Plain writing for an outside reader | **3 — exceeds** | The key policy action is still in the first half under the largest exposure: “**INV-4141 is more than 60 days overdue, so the policy's hold rule is triggered.**” The later section now avoids repeating that conclusion, so the text is more concise while preserving the decision roles and notification condition. |

### What changed since Round 2

- The later Harbourline policy bullet was shortened: it no longer repeats that the hold is triggered or that no approved hold is recorded. Those material facts remain, once, in the largest-exposure section.
- This makes the summary more concise and keeps the bank-facing conclusion near the exposure that causes it.
- No facts, figures, citations, or grades changed. The two remaining grade limits are unchanged: the summary does not give Harbourline’s credit-limit comparison, and the permitted figures do not provide a reason for the dispute.

**New grades: 2, 2, 3, 3, 3.**

### Three changes that would improve the summary further

1. **Add Harbourline’s credit-limit comparison.** State the **25,000** credit limit from `copperleaf/customers.csv` row 2 and that the **10,211.79** balance is **40.85%** of it. Cite the customer-list row. This is the only available change that would increase a grade: criterion 2 would become **3**.
2. **Make the source list match the facts used.** The summary says “**Credit limits are not part of this summary**,” yet it discusses the policy condition based on a limit. If the writer adds the comparison above, add `copperleaf/customers.csv` to the Sources line and remove that sentence. This will make the evidence trail complete and avoid an unnecessary limitation for the bank reader.
3. **Add Rosa’s sign-off and check the final rendered length.** The goal says Rosa signs a one-page bank summary, but this draft has no prepared-by/sign-off line. Add a concise sign-off such as “Prepared for approval by Rosa, Finance Manager” and have Rosa confirm the final rendered document still fits one page before it is sent. This strengthens the deliverable’s readiness without claiming that Rosa has approved it.
