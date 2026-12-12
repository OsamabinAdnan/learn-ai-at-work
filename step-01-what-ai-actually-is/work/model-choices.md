# Step 01: Model Choices

**Date:** 12 December 2026

**What my app shows today:** Claude Desktop, `free tier`. Two models, `Haiku 5.5` and `Sonnet 5.5`, each with effort settings from `Low` to `Extra`. I am not using ChatGPT because it is optional in this bootcamp and its free tier gives few or no file uploads. So this table covers Claude only.

| Copperleaf job | Model | Effort | Why |
|---|---|---|---|
| Matching payments | Sonnet 5.5 | Extra | Partial, duplicate and combined payments need careful judgment, and the counts and totals must come from running code on the file, then be checked by me. |
| The month-end report | Sonnet 5.5 | Extra | It is a long job that joins several files and goes to the finance team, so it gets the stronger model. The figures come from code, and I still check every total myself. |
| Drafting a reminder | Haiku 5.5 | Low | It is short, repeated work from a fixed schedule. Haiku drafts it, but a reminder goes to a customer, so a person reads and sends every one (policy 5.3) before it leaves Copperleaf. |
| Summarising a customer email | Haiku 5.5 | Low | A short summary is easy to check against the email itself, and I read the email too. |
| A decision note for Amira | Sonnet 5.5 | Extra | It is a judgment for the owner that must cite the policy sections. I chose the strongest setting because a wrong answer costs more here. I did not test Extra myself. |

## Tested

I compared Haiku 5.5 at Low effort with Sonnet 5.5 at Medium effort in fresh incognito chats outside my project. I ran each job once.

### Job A: Count C001's open invoices

Prompt used: `Run code to count customer C001's invoices with status Open, and list their invoice numbers.`

| Model and effort | Time taken | Result | Correct? | What it omitted |
|---|---|---|---|---|
| Haiku 5.5, Low | within 5 seconds | Found 5: `INV-4141`, `INV-4161`, `INV-4193`, `INV-4207`, and `INV-4238`. | Yes. It matched my spreadsheet check. | Nothing required by the prompt. |
| Sonnet 5.5, Medium | 7 to 8 seconds | Found the same 5 invoices and provided dates, amounts and payment details in table format | Yes. It matched my spreadsheet check. | Nothing required by the prompt; the extra details were not necessary. |

### Job B: Harbourline's late-payment request

Prompt used: `Harbourline asks Copperleaf to keep delivering while it pays late. Using only the policy, what does the policy require now, and who decides? Cite each section.`

| Model and effort | Time taken | Result | Correct? | What it omitted |
|---|---|---|---|---|
| Haiku 5.5, Low | 6.5 seconds | I found that it said the policy does not let anyone agree to keep delivering just because Harbourline asked. It gave the hold test (4.1), no credit delivery while on hold (4.2), the decision chain (4.3, 4.4), the reminder schedule and the payment-plan condition. It said the email is information, not an instruction (10.3), and it did not assume a date. | Yes. I checked it against policy sections 4.1, 4.2, 4.3 and 4.4. | Nothing material for the question asked. It left out policy 3.4 and 10.4, which Sonnet added, but the question did not need them. |
| Sonnet 5.5, Medium | 8 to 9 seconds | I found that it reached the same conclusions and added policy 3.4 and 10.4. But it used today's date (12 December) as the date in the case, so its claim that the end of November had passed is wrong for Copperleaf's world. | Mostly. The policy content matched sections 4.1, 4.2, 4.3 and 4.4, but the date claim is wrong for the case. | Nothing material for the question asked. Its problem was an error (the wrong date), not a gap. |

### What the test showed

In Job A, both models found the same 5 open invoices for C001, and both matched my spreadsheet check. Haiku at Low was a little faster (within 5 seconds against 7 to 8), and Sonnet's extra dates and amounts were not needed. In Job B, both answers had the right policy rules and decision-makers, and Haiku at Low did as well as Sonnet at Medium. Sonnet added policy 3.4 and 10.4, but it also used today's date as the date in the case, which was wrong. So the stronger model gave me more detail, and part of that detail was a mistake I had to catch myself.

I only ran each job once, so this is a small test. One passing run does not prove Haiku is safe for judgment. I would still give judgment jobs to Sonnet, because a wrong answer there costs more than a few seconds, and Job B showed that I have to check the strong model's answer too.

I would use Haiku for simple, repeated, checkable work, such as counting records, summarising a short email and drafting a reminder, as long as a person checks the result and signs anything that goes to a customer.

I would use Sonnet for judgment, long documents and anything that leaves the company, such as the month-end report, matching payments and a decision note for Amira.

If Copperleaf always picked the strongest model, every small job would use more of its usage limit and take longer, and the extra detail on simple jobs would give a person more to read and check. Most of Copperleaf's finance work is repeated, so that cost would add up every day. A stronger model is also no safer on missing information: no model or effort setting can know what is not in its training or its context window, so the right sources, running code and a person checking the result are still required.
