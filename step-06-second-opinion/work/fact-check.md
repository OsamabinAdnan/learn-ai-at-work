# Fact-check list for bank-summary.md

Every figure and policy claim, with its source. The "Confirmed by me" column stays empty until I personally verify each line.

## Figures

| Claim | Source | Confirmed by me |
| --- | --- | --- |
| 36,878.25 total owed | Total of amount_open in figures.csv rows 2–41 | Yes, matches step 04 checked figure exactly |
| 40 open invoices | Count of rows 2–41 in figures.csv | Yes, counted header row 1 plus 40 data rows (2-41) |
| 17,765.64 overdue and undisputed | Total of amount_open where age_band is 1-30, 31-60, 61-90 in figures.csv | Yes, matches step 04 checked figure exactly |
| 24 invoices not yet due | Count of rows where age_band is "Not yet due" in figures.csv (rows 17–40) | Yes, counted rows 17-40 = 24 rows |
| 18,028.55 not yet due | Total of amount_open where age_band is "Not yet due" in figures.csv | Yes, matches step 04 checked figure exactly |
| 15 invoices overdue, undisputed | Count of rows where age_band is 1-30, 31-60, 61-90 in figures.csv (rows 2–16) | Yes, counted rows 2-16 = 15 rows |
| 1 disputed invoice | Count of rows where age_band is "Disputed" in figures.csv (row 41) | Yes, found row 41 with age_band "Disputed" |
| 1,084.06 disputed amount | amount_open in figures.csv row 41 | Yes, found in row 41: amount_open = 1084.06 |
| 11 invoices 1 to 30 days overdue | Count of rows where age_band is "1-30" in figures.csv (rows 6–16) | Yes, counted rows 6-16 = 11 rows |
| 12,441.91 amount 1 to 30 days overdue | Total of amount_open where age_band is "1-30" in figures.csv | Yes, matches step 04 checked figure exactly |
| 3 invoices 31 to 60 days overdue | Count of rows where age_band is "31-60" in figures.csv (rows 3–5) | Yes, counted rows 3, 4, 5 = 3 rows |
| 3,908.97 amount 31 to 60 days overdue | Total of amount_open where age_band is "31-60" in figures.csv | Yes, matches step 04 checked figure exactly |
| 1 invoice 61 to 90 days overdue | Count of rows where age_band is "61-90" in figures.csv (row 2) | Yes, counted row 2 only = 1 row |
| 1,414.76 amount 61 to 90 days overdue | amount_open where age_band is "61-90" in figures.csv row 2 | Yes, matches step 04 checked figure exactly |
| INV-4199, 33 days overdue | invoice_number and days_overdue in figures.csv row 41 | Yes, row 41 shows INV-4199 with days_overdue = 33 |
| INV-4199 is Brickyard Bistro | customer_name in figures.csv row 41 | Yes, row 41 shows customer = "Brickyard Bistro" |
| Harbourline Hotels Group owes 10,211.79 | Sum of amount_open for Harbourline Hotels Group in figures.csv (rows 2, 3, 4, 7, 15) | Yes, summed rows 2+3+4+7+15: 1414.76+1115.12+2583.78+2852.39+2245.74 = 10211.79 |
| 40.85 percent of credit limit | Calculation: 10,211.79 ÷ 25,000 × 100 | Yes, calculated: 10211.79 ÷ 25000 × 100 = 40.8476%, shown as 40.85% |
| Harbourline credit limit is 25,000 | credit_limit for C001 (Harbourline Hotels Group) in customers.csv row 2 | Yes, customers.csv row 2 shows C001 with credit_limit = 25000 |
| Harbourline has 5 open invoices | Count of rows where customer is "Harbourline Hotels Group" in figures.csv (rows 2, 3, 4, 7, 15) | Yes, counted 5 Harbourline rows in figures.csv |
| INV-4141, 1,414.76, 72 days overdue | invoice_number, amount_open, days_overdue in figures.csv row 2 | Yes, row 2 shows INV-4141, 1414.76, 72 days overdue |
| INV-4161, 1,115.12, 58 days overdue | invoice_number, amount_open, days_overdue in figures.csv row 3 | Yes, row 3 shows INV-4161, 1115.12, 58 days overdue |
| INV-4193, 2,583.78, 38 days overdue | invoice_number, amount_open, days_overdue in figures.csv row 4 | Yes, row 4 shows INV-4193, 2583.78, 38 days overdue |
| INV-4207, 2,852.39, 29 days overdue | invoice_number, amount_open, days_overdue in figures.csv row 7 | Yes, row 7 shows INV-4207, 2852.39, 29 days overdue |
| INV-4238, 2,245.74, 5 days overdue | invoice_number, amount_open, days_overdue in figures.csv row 15 | Yes, row 15 shows INV-4238, 2245.74, 5 days overdue |

## Policy claims

| Claim | Source | Confirmed by me |
| --- | --- | --- |
| Payment due 30 days from invoice date | Policy version 4.0, section 2.1: "Payment is due 30 days from the invoice date." | Yes, found exact text in section 2.1, rule in force |
| Policy version 4.0 effective 1 March 2026 | Policy document header: "Version 4.0, Effective: 1 March 2026" | Yes, found in header table: Version 4.0, Effective from 1 March 2026 |
| Friendly email at 7 days | Policy section 5.1: "7 days after the due date: a friendly email reminder" | Yes, found in section 5.1 table row 1: "7 | Friendly reminder email | Credit Controller" |
| Second reminder with statement at 21 days | Policy section 5.1: "21 days: a second reminder email, with an up-to-date statement" | Yes, found in section 5.1 table row 2: "21 | Second reminder, with a statement of the account | Credit Controller" |
| Phone call at 35 days | Policy section 5.1: "35 days: a phone call from the Credit Controller" | Yes, found in section 5.1 table row 3: "35 | Phone call to the customer's accounts contact | Credit Controller" |
| Final notice at 45 days | Policy section 5.1: "45 days: a final notice letter, signed by the Finance Manager" | Yes, found in section 5.1 table row 4: "45 | Final notice, signed by the Finance Manager | Finance Manager" |
| Hold at 60 days | Policy section 5.1: "60 days: the account is placed on hold" | Yes, found in section 5.1 table row 5: "60 | Account placed on hold (section 4) | Finance Manager" |
| Hold when invoice more than 60 days overdue | Policy section 4.1: "An account is placed on hold when: any single invoice is more than 60 days overdue" | Yes, found in section 4.1: "any invoice is more than 60 days overdue" |
| Hold when balance more than 10% over limit | Policy section 4.1: "An account is placed on hold when: the customer's balance is more than 10% above their credit limit" | Yes, found in section 4.1: "the balance is more than 10 percent over the credit limit" |
| No new orders on credit while on hold | Policy section 4.2: "While an account is on hold, no new orders are delivered on credit terms" | Yes, found in section 4.2: "no new orders are delivered on credit" |
| Credit Controller proposes hold, Finance Manager approves | Policy section 4.3: "The Credit Controller proposes the hold and the Finance Manager approves it" | Yes, found exact text in section 4.3 |
| Owner told same day if limit above 10,000 | Policy section 4.3: "For a customer whose limit is above 10,000, the Owner is told the same day" | Yes, found exact text in section 4.3 |
| Reminders stop for disputed invoice | Policy section 6.2: "Reminders stop for the disputed invoice" | Yes, found in section 6.2: "Reminders stop for a disputed invoice until the dispute is settled" |
| Other invoices still chased | Policy section 6.2: "while other invoices on the same account continue to be chased" | Yes, found in section 6.2: "Other invoices on the same account are still chased" |

## Sentences with no source

None. Every statement traces to figures.csv, customers.csv, or the policy.

## Policy section 4 or 5 rules left out

Checking sections 4.1, 4.2, 4.3 and 5.1 of the policy:

**Section 4.1** (Hold triggers): Both rules covered (60 days overdue, 10% over limit).

**Section 4.2** (What hold means): Covered (no new orders on credit).

**Section 4.3** (Hold approval process): All points covered (Credit Controller proposes, Finance Manager approves, Owner notification for limits above 10,000).

**Section 5.1** (Reminder schedule): All six steps covered (7 days, 21 days, 35 days, 45 days, 60 days, plus the opening line about counting from due date).

**Rules left out:** None. All section 4 and 5 rules relevant to late accounts are included in the summary.

---

Checked by: Osama bin Adnan  
Date: 16 December 2026

---

## Before and after: testing the sixth project rule

**The rule added:** "Anything written for someone outside Copperleaf comes with a fact-check list: every figure and policy claim on its own line with its exact source (file, row or policy section), and an empty "Confirmed by me" column for the person who checks it."

### Before the rule (Chat 2)

Request: "In a new thread that sees only this message: write Copperleaf's bank a three-line note on how much customers owe as of 2 November 2026. Use only the files in this folder, no connectors or web search."

**What I received:**

As at 2 November 2026, Copperleaf Supply's credit customers owe 36,878.25 across 77 open invoices.

This is after applying 28,954.69 of payments received up to 30 October 2026, and includes 1,084.06 on one disputed invoice.

Receipts of 2,413.22 that cannot yet be matched to an invoice are not included and are held as unallocated pending review.

The note came with explanations of how the figures were calculated, judgement calls to check, and working notes - but **no fact-check list**. To verify the figures, I would need to trace each one myself through the working notes.

### After the rule (Chat 3)

Request: Same message, in a new chat after adding the sixth rule to project instructions.

**What I received:**

The same three-line note (with updated content), but this time it came in a draft file `bank-note-draft.md` with:

1. **The three-line note** at the top
2. **A complete fact-check list table** with 14 rows:
   - Each figure and policy claim on its own line
   - The exact source (file, row or section) for each
   - An empty "Confirmed by me" column ready for my check
3. Working notes showing the calculations
4. Decisions for Rosa before sending

**Result:** The rule works. After adding it, anything written for the bank now arrives with its own fact-check list, making human verification much faster. Every figure can be checked in minutes by going directly to its cited source, rather than working through explanations to find where each number came from.
