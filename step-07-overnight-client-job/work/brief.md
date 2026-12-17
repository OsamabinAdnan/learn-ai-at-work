# Brief: overnight statement pack (Step 07)

**Goal.** For every Copperleaf customer with an invoice past its due date on Monday 2 November 2026, make a statement of account and, where policy 5.1 calls for a letter, a draft reminder at the highest stage reached. Rosa checks and signs in the morning. Nothing is sent, and nobody is contacted.

**Inputs (only these).**
- `step-04-three-deliverables/work/claude/figures.csv`: open invoices, days overdue as at 2 Nov 2026, and disputed status. Step 04's figures passed their checks, so use this file as written.
- `copperleaf/customers.csv`: customer IDs and names. Do not copy contact emails, phone numbers or bank details into any output.
- `copperleaf/policies/credit-and-collections-policy.md`, version 4.0: sections 4, 5, 6.2, 10 and 11.
- Do not use `archive/`, the 2025 credit-limit sheet, `payments-week-44.csv`, `invoices.csv`, or the superseded rules in Appendix A (45-day terms, 90-day hold, 1,000 credit-note limit).

**Scope.**
- A customer is in the pack if it has at least one invoice with days overdue above 0.
- Use `days_overdue` as given. Re-check it against the due dates, but do not recompute it another way.
- Disputed invoices appear on the statement, marked "in dispute". They get no reminder (6.2). Other invoices on the same account are still chased.

**Stage rule (policy 5.1).** For each undisputed overdue invoice, take the highest stage its days overdue has reached. A customer's reminder follows its highest stage.

| Days overdue | Stage | Action (who) | Draft in pack? |
| --- | --- | --- | --- |
| 7 | 7-day | Friendly reminder email (CC) | Yes |
| 21 | 21-day | Second reminder with statement (CC) | Yes |
| 35 | 35-day | Phone call (CC) | No letter. Listed as a call due |
| 45 | 45-day | Final notice (Finance Manager signs, 5.1 and 11) | Yes, with Finance Manager signature block |
| 60 | 60-day | Hold proposed by CC, approved by FM (4.3) | Final notice drafted at 45-day stage. Hold listed under Needs a person |
| under 7 | none | nothing | No |

**Output** (all in `step-07-overnight-client-job/work/statement-pack/`, nothing else changed).

One file per customer, named `<customer_id>-<short-name>.md`, e.g. `C001-harbourline.md`. Each file has:
1. A header reading **DRAFT, NOT SENT**, with the customer ID, account name and as-at date 2 Nov 2026.
2. **Statement:** every open invoice (due and not yet due), with invoice number, invoice date, due date, amount open, days overdue and status (Overdue, Not yet due or In dispute). Show the overdue total without the disputed amount, the disputed amount on its own line, and the balance.
3. **Draft reminder** (only if the stage table calls for one). Address it to "the accounts team, [customer name]". State the stage and policy section, for example "7-day friendly reminder, policy 5.1". Use no contact names and no email addresses. Sign off as Copperleaf Supply finance; for a 45-day notice, leave a "Finance Manager, to sign" block.
4. **Fact-check list:** each figure and policy claim on its own line, with its exact source (file, invoice number or row, and policy section), and an empty "Confirmed by me" column. Required on every statement and draft, because each goes to a customer.

**index.md** has four parts, in this order:
1. **Control totals:** customers in the pack, overdue invoices in the pack, total overdue (including disputed), the disputed amount on its own line, and the undisputed overdue total.
2. **Table of every customer in the pack:** customer ID, name, undisputed balance overdue, each overdue invoice with its stage, and the file name.
3. **Needs a person:** anything the policy does not settle, written down rather than guessed. Include holds, phone calls, missing dispute records, and anything that does not reconcile.
4. **Self-checks run:** totals recomputed by a tool and matched, a fact-check list in every customer file, no contact names, emails or bank details in any file, and no file outside `statement-pack/` changed.

**Checks before the job reports done.** Recompute every total with a tool, not by reading. Confirm the stage of each invoice against the table above. Confirm no customer's balance is more than 10 percent over its limit (4.1).

**Needs a person (known from the files before the run):**
- **Harbourline (C001):** INV-4141 is 72 days overdue, which triggers the 60-day hold (4.1). The Credit Controller proposes and the Finance Manager approves (4.3). The limit is 25,000, so the Owner is told the same day. `customers.csv` marks the account "Active - under review", but no hold is recorded in the files.
- **Brickyard (C004):** INV-4199 is shown as disputed at 33 days. Policy 6.1 requires a dispute log with the invoice, reason and evidence within 2 working days. None of the files contains that log.
- **Pocket Espresso (C009):** 35-day phone call due (CC). No letter is drafted at this stage.
- **Templates:** policy 5.2 says reminders come from approved templates, but no template wording is in the files. Drafts are plain and must be checked against the approved wording.
- **Payments:** statements rely on `figures.csv` as it stands. `payments-week-44.csv` is outside this brief, so any payment not already reflected there is not covered.
