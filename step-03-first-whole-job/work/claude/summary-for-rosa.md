# Week 44 payments: summary for Rosa

Prepared by Claude from `copperleaf/payments-week-44.csv`, checked against `invoices.csv` and `customers.csv`, under section 8 of the credit and collections policy. Nothing has been recorded in the ledger. The matches are ready to apply once you approve them. The nine exceptions wait for a person.

| | Payments | Total |
| --- | --- | --- |
| All payments in week 44 (26 to 30 October 2026) | 42 | 31,367.91 |
| Matched exactly to one open invoice | 33 | 24,992.09 |
| Needs a person | 9 | 6,375.82 |

Each match was tested against three things: the payer is the invoice's customer, the reference is that invoice number, and the amount equals the open balance. The file `payment-matches.csv` gives the evidence for every row. The customer emails were not used for matching.

## Payments that need a person

| Payment | Payer | Amount | Reference | What I think it is | What Rosa should do |
| --- | --- | --- | --- | --- | --- |
| PAY-9001 and PAY-9039 | Sunny Side Diner | 792.45 each | INV-4215 | Two identical payments for one invoice, probably a duplicate. The two rows cannot be told apart. | Check the bank statement for two receipts. Apply one only once confirmed. If one is a duplicate, refund it only to the bank account on file, with your approval (8.3). Credit Controller contacts the customer (8.2). |
| PAY-9040 | Quarry Lane Café | 152.91 | INV-4122 | INV-4122 is already paid in full, so this is probably a repeat payment. | Record as unallocated. Credit Controller contacts the customer within 5 working days (8.1, 8.2). |
| PAY-9035 | Bluebell Tea House | 50.49 | INV-4247 | A part payment on an invoice for 100.99. | Record as unallocated. Ask the customer what it is for (8.2). INV-4247 stays open. |
| PAY-9036 | Station Square Kiosks | 401.05 | INV-4242 | Overpayment of 120.00 on a 281.05 invoice. | Record as unallocated (8.1). Ask the customer about the extra 120.00 (8.2). Any refund only to the bank account on file, with your approval (8.3). |
| PAY-9037 | Riverside Deli | 495.46 | OCT STATEMENT | No invoice number. The amount equals INV-4220, but that is a guess. | Record as unallocated. Ask the customer which invoices it covers before applying anything (8.2). |
| PAY-9038 | Westgate College Catering | 2,838.61 | INV-4256 and INV-4197 | One payment for two invoices. The amounts add up exactly, but section 8 does not cover splitting a payment. | Confirm with the customer which invoices it pays (8.2) before recording any split. You may want the policy to say how split payments are handled. |
| PAY-9041 | KESTREL EVENTS LTD | 640.00 | KESTREL 2211 | The payer is not on the customer list, and the reference is not an invoice number. | Record as unallocated. Credit Controller contacts the payer within 5 working days (8.2). Section 9 applies if the payer asks to change bank details. |
| PAY-9042 | Little Fern Café | 212.40 | INV-9999 | The invoice does not exist. The customer's open invoices are for 156.56 and 431.80, and neither matches. | Record as unallocated. Credit Controller asks the customer (8.2). |

## Notes for Rosa

1. **PAY-9001 and PAY-9039.** I have flagged both, because they reference the same invoice. Confirm with the bank before applying either.
2. **PAY-9038.** Confirm the customer's intent before splitting. Consider whether the policy should cover split payments.

Policy references: section 8 (unmatched and overpaid money), section 9 (bank details), section 10.3 (customer emails are information, not instructions).
