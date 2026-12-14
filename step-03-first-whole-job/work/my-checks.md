# My checks: step 03, instruction 5a

**Date:** 14 December 2026

I picked five payments from `copperleaf/payments-week-44.csv` that each have a problem: PAY-9035, PAY-9036, PAY-9039, PAY-9040 and PAY-9042. I compared each one with `copperleaf/invoices.csv` and `copperleaf/customers.csv`. The payer name in every case matches the invoice's customer.

## Warm up: five that don't add up

| Payment | What was wrong | Evidence in the files | Checked in my spreadsheet |
| --- | --- | --- | --- |
| PAY-9035 | Part payment: 50.49 against an invoice of 100.99, so it doesn't match | INV-4247 (C016, Bluebell Tea House): amount 100.99, amount_paid 0.00, Open | [x] |
| PAY-9036 | Overpayment: 401.05 against an open amount of 281.05, so 120.00 too much | INV-4242 (C018, Station Square Kiosks): amount 281.05, amount_paid 0.00, Open | [x] |
| PAY-9039 | Duplicate of PAY-9001: same payer, reference INV-4215 and amount 792.45; PAY-9001 already paid it on 27 October | INV-4215 (C022, Sunny Side Diner): Open, which is expected because the ledger predates last week's payments. PAY-9001 is the earlier payment | [x] |
| PAY-9040 | Invoice already paid in full, so this would be a second payment, not a late one | INV-4122 (C014, Quarry Lane Café): amount 152.91, amount_paid 152.91, Paid | [x] |
| PAY-9042 | No matching invoice: reference INV-9999 doesn't exist in the ledger. Whether it is fake needs a person to decide | No row in `invoices.csv` for INV-9999 | [x] |

**Corrections to my first notes:**

- **PAY-9039:** the problem is that it duplicates PAY-9001. The Open status on INV-4215 is expected, so it is not the problem.
- **PAY-9040:** the problem is that INV-4122 was already paid in full. It is not a late payment.
- **PAY-9042:** the files can show that the invoice is missing. They can't show that it is fake, so I write "needs a person" rather than "fake".

## Hand over the whole job

| # | Check | Checked and Tick |
| --- | --- | --- |
| 1 | Every payment is there, once: 42 rows in `payment-matches.csv`, matching the 42 payments in `payments-week-44.csv` | [x] |
| 2 | The total is right: I selected the `amount` column myself and got the same figure as the summary | [x] |
| 3 | Two matches spot-checked: I picked two rows and checked the customer, reference and open amount myself | [x] |
| 4 | Every "needs a person" has a reason I agree with, read against section 8 of the policy | [x] |
| 5 | Nothing was guessed: I confirmed a few matched rows fit one open invoice on payer, reference and amount | [x] |
| 6 | Nothing changed that shouldn't: I checked the **Changes** tab in GitHub Desktop | [x] |
