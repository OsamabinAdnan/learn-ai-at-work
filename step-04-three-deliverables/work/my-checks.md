# My checks: Step 04

**Report date:** Monday 2 November 2026

**Today's date:** Tuesday 15 December 2026  

**Figures source:** `work/claude/figures.csv`


## Figure checks

| Check | Result | Evidence / notes |
| --- | --- | --- |
| Grand total by hand | **Passed** | I checked that `figures.csv` includes the `amount_open` column and added its figures. The total is 36,878.25, matching the reported total and the sheet's grand total. |
| Oldest invoice age | **Passed** | I checked INV-4141: its due date is 22 August 2026. From 22 August to 2 November 2026 is 72 days, so it belongs in the 61–90 band. |
| Payment applications | **Passed** | A matched payment invoice and INV-4197, which Rosa's decision cleared, do not appear as open in `figures.csv`. |
| Disputed invoice | **Passed** | INV-4199 appears separately as `Disputed`, for 1,084.06, and is not included in the age-band overdue totals. |

## Deliverable checks

| Check | Result | Evidence / notes |
| --- | --- | --- |
| Sheet formulas | **Passed** | I opened the Summary tab and confirmed that a band total shows a formula rather than a typed number. |
| All three deliverables agree | **Passed** | The sheet, memo and slides each show total owed of 36,878.25 and overdue total of 17,765.64. |
| No rounded figures in slides | **Passed** | The slides show figures without rounding, including 36,878.25 rather than 36.9k. |
| Artifacts remain private | **Passed** | I checked sharing for the sheet, memo and slides; each is still private. |
| Exported copies open and match | **Passed** | `aged-receivables.xlsx`, `overdue-memo.docx` and `monday-slides.pptx` all opened correctly and match their artifacts. |
| Memo policy claims | **Passed** | I checked the memo citations against `copperleaf/policies/credit-and-collections-policy.md`: sections 4.1–4.3 and 11 support the hold and approval roles; section 5.1 supports the reminder stages and final notices; section 5.2 and section 6.2 support stopping reminders for the disputed invoice; and section 6.1 supports the dispute-log record check. |

## Settled figures

| Category | Amount |
| --- | ---: |
| Not yet due | 18,028.55 |
| 1–30 days | 12,441.91 |
| 31–60 days | 3,908.97 |
| 61–90 days | 1,414.76 |
| Over 90 days | 0.00 |
| Disputed | 1,084.06 |
| **Total still open** | **36,878.25** |
| **Total overdue** | **17,765.64** |
| **Unallocated payments** | **2,413.22** |

## Completion

All Step 04 checks recorded above have been completed.
