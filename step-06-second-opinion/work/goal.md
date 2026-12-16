# Goal and grading guide: Copperleaf one-page summary for its bank

## Goal

A one-page summary of what Copperleaf Supply's customers owe, written for its bank, as of Monday 2 November 2026. Rosa signs it, and the bank relies on every figure in it.

## Sources

- Figures: step-04-three-deliverables/work/claude/figures.csv (the checked figures)
- Credit limits: copperleaf/customers.csv
- Rules: copperleaf/policies/credit-and-collections-policy.md, version 4.0 only. The rules in Appendix A are superseded and must not be used.

## How to grade

Grade each criterion 1 (not yet), 2 (meets) or 3 (exceeds). A wrong figure in criterion 1, 2 or 4 caps that criterion at 1, whatever the writing is like. A failed check outweighs a grade.

### 1. Totals and age bands

Overdue means past the due date and not fully paid (policy Appendix B). The undisputed overdue total is the headline. A disputed invoice is overdue too, but it is shown separately, not inside the bands.

- **1:** The total owed, the undisputed overdue total, any age band or the disputed amount is wrong, missing or can't be traced to figures.csv. Or a disputed invoice is folded into the bands or the overdue headline.
- **2:** The total owed, the undisputed overdue total and each age band (1 to 30, 31 to 60, 61 to 90 days) match figures.csv exactly to the cent, and the bands add up to the undisputed overdue total. The disputed invoice appears on its own line with its amount.
- **3:** As 2, and the summary reconciles the total: undisputed overdue, disputed and not yet due together equal the total owed, each stated. The disputed invoice's days overdue and the reason for the dispute are given.

### 2. Largest single exposure

An exposure is what a customer owes in total, due or not yet due. An invoice is not an exposure.

- **1:** Names an invoice, names the wrong customer, or gives a balance that doesn't match that customer's open invoices in figures.csv.
- **2:** Names the customer with the largest total owed, with a balance that equals the sum of its open invoices in figures.csv, exactly to the cent.
- **3:** As 2, and places that balance against the customer's credit limit in customers.csv, stating the limit and the share of it used.

### 3. What the policy does about late accounts

- **1:** Uses a superseded rule from Appendix A, or misstates the hold rule or the reminder schedule.
- **2:** States the reminder schedule (section 5.1) and the hold rule (section 4.1), and says correctly whether the largest exposure's account meets the hold trigger.
- **3:** As 2, and also states that reminders stop for a disputed invoice while other invoices are still chased (sections 5.2 and 6.2); who proposes and approves a hold, and that the Owner is told when the limit is above 10,000 (section 4.3). It says whether a hold is in place or only triggered, and does not assume an approval the files don't show.

### 4. True to the sources and the date

- **1:** Any figure, date or rule that can't be traced to the named files, or taken from outside them (for example from archive/ or an old sheet); the summary is not dated as of 2 November 2026; or it includes bank details, contact names, email addresses or phone numbers (policy section 10.1).
- **2:** Every figure, date and rule traces to a named file, the date is stated, and no confidential customer details appear.
- **3:** As 2, and each figure or rule carries a short reference to its file and row, or its policy section, so a reader can check it without asking.

### 5. Plain writing for an outside reader

- **1:** Runs past one page. Or it uses internal language (bootcamp, project, step, "Worker", internal process). Or it defines basics the bank already knows, such as receivables or credit limits. Or it gives a reason for a customer's lateness that the files don't support. Or it leaves out the explanation of the disputed invoice or whether the hold rule is triggered.
- **2:** Fits on one page, and reads without needing Copperleaf's internal files. No internal language, no basic definitions, no confidential details. Each material exception is explained in a sentence: the disputed invoice, and whether the hold rule is triggered.
- **3:** As 2, and every sentence is one the bank can act on, with no padding. The total, the overdue figures by band, the largest exposure and the policy action are all in the first half of the page.
