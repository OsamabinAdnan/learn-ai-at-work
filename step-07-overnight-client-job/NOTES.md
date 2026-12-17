# Step 07: Overnight Client Job - NOTES

## Route and hours

**Route:** Full route (free tier - simulated cloud run)

**Free tier adaptations:**
- Skipped instruction 4 (set up cloud project - not available on free tier)
- Simulated instruction 5 (ran job manually in main project, not as scheduled cloud task)
- Skipped instruction 6 (review branch - no branch created on free tier)
- Completed instruction 7 (all 6 morning checks with same verification)
- Completed ➕ instruction 8 (optional - instructions or memory test)
- Skipped instruction 9 (merge branch - cloud run only, no branch to merge)
- Completed instruction 10 (finish - this NOTES.md)

**Hours in class:** 0 (self-study)  
**Hours at home:** 5  
**Hours in total:** 5

---

## What the cloud project can reach and can't

**Can reach:**
- `step-04-three-deliverables/work/claude/figures.csv` (checked figures)
- `copperleaf/customers.csv` (customer IDs and names only, no contact details)
- `copperleaf/policies/credit-and-collections-policy.md` v4.0 (sections 4, 5, 6.2, 10, 11)

**Cannot reach/must not use:**
- `archive/` folder
- 2025 credit-limit sheet
- `payments-week-44.csv`
- `invoices.csv`
- Superseded rules in policy Appendix A (45-day terms, 90-day hold, 1,000 credit-note limit)

**Why this matters:** This prevents the overnight job from using stale or wrong files. The brief must explicitly list what files to read and what to exclude.

**On free tier:** Simulated - not run unattended. I ran the job manually in my main project instead of using a cloud project with scheduled tasks.

---

## Answers

### 1. Final assessment: A New AI Worker

**Question:** Nisha now has a brief, a standing instruction, and a worker that runs the job while she sleeps. That is an AI Worker, by the definition this book uses. What else would she need to build before she could hand the finished pack to Rosa in the morning, with no checks of her own?

**My answer:**

Nisha would need several things before Rosa could use the pack directly:

1. **A review contract** - a clear document telling Rosa exactly what to check and how to check it, so she doesn't need to redo all the work. The six morning checks I did were thorough but took time. Rosa needs a faster 5-minute check that catches the important problems.

2. **Clear authority boundaries** - the brief should state what the worker decides on its own vs what goes to "Needs a Person" for Rosa's decision. Right now that's implicit, not written down.

3. **Better validation built into the worker** - automated checks for control totals, stage matching, and forbidden content (contact names, @ symbols, bank) so Rosa doesn't have to run these manually every morning.

4. **Knowledge management** - instruction 8 showed that memory isn't reliable. The worker needs a system that guarantees it uses the right files (checked figures, current policy v4.0) and never touches archive or superseded rules. The brief helps but isn't enough long-term.

5. **Error logging** - when the worker hits an edge case or uncertainty, it should log exactly what it couldn't decide and why, not just list it in "Needs a Person".

6. **Governance rules** - written policies about who approves changes to the brief, who can override the worker's decisions, and what to do when the worker gets something wrong.

The brief and standing instructions are a good start, but Rosa needs a full system she can trust and verify quickly, not just output to check line by line.

---

### 2. Questions for discussion

**Question 2a:** When you wrote the brief for the overnight job, what was the hardest part to get right? What would you do differently if you wrote another brief tomorrow?

**My answer:**

The hardest part was being specific about what files to use and what to exclude. I had to explicitly list that the job should NOT use archive files, the superseded policy rules, or payments-week-44.csv. Without those exclusions, the AI might have used the wrong version of something.

The stage rule table was also tricky - I had to map days overdue to the five stages (7-day, 21-day, 35-day, 45-day, 60-day) and explain that the 35-day stage is a phone call with no letter, and the 60-day stage still sends a 45-day letter with the hold escalated separately.

If I wrote another brief tomorrow, I would:
- Add a "Before you start" section telling the worker to list what files it found and confirm they're the right versions
- Be more explicit about the "Needs a Person" section format - what goes there and what doesn't
- Specify exact wording requirements for letters, like "no payment deadlines unless the policy states them"
- Add a final instruction: "Save a log of your decisions and which policy sections you used"

**Question 2b:** The morning check found two mistakes in the index. Could better instructions in the brief have prevented them? Or are checks always necessary, no matter how good the brief?

**My answer:**

The two mistakes were:
1. Invoice count: index said 15 but should be 16 (INV-4245 at 2 days overdue was miscounted)
2. Stage errors: INV-4161 shown as "60-day" instead of "45-day", INV-4193 shown as age band "31-60" instead of stage "35-day"

Could the brief have prevented these? Maybe partially. I could have:
- Explicitly said "count ALL invoices with days_overdue >= 1, including those under 7 days"
- Given examples: "INV-4245 at 2 days gets no reminder but IS counted as overdue"
- Stated "use stage names (7-day, 21-day, etc.), never age bands (0-30, 31-60)"

But I still think checks are always necessary. Even a perfect brief can't prevent every mistake because:
- The AI might misread a file or miscount
- Edge cases like "exactly 60 days" need human judgment
- The brief itself might have ambiguities I didn't see
- Files might change between when the brief was written and when the job runs

The morning checks caught these problems before anyone signed the letters. That's their job. Better briefs reduce mistakes, but they don't eliminate the need for verification.

**Question 2c:** Instruction 8 tested whether Claude relied on memory or the files. What did you find, and why does it matter for overnight work?

**My answer:**

I started a fresh thread and asked "Without reading any file: what is Copperleaf's reminder schedule?" Claude correctly refused to answer from memory and said "I don't know" and asked to read the files instead. That's exactly right.

Why it matters for overnight work:
- **Memory can be stale or wrong.** Claude might remember an old version of the policy (45-day terms from Appendix A) instead of the current one (30-day terms, v4.0)
- **The brief must list exact files.** The worker can't rely on "knowing" where things are - it must be told explicitly
- **Different workers have different memory.** If I switch between projects or sessions, they might remember different things
- **Files are the source of truth, always.** This is why instruction 3 (what the cloud project can reach) matters so much

For overnight work, the brief must specify every file to read, with its exact path and version, and explicitly exclude what NOT to use. Never assume the worker "knows" anything.

---

### 3. Which morning check found the most, and what I would change in the brief

**Check that found the most:** Check 2 (stages vs step 05) found 2 errors in the C001 Harbourline row - INV-4161 wrong stage and INV-4193 showing age band instead of stage. Check 1 also found 1 error (invoice count 15 vs 16).

**What I would change in the brief:**

1. **Add explicit examples of edge cases:**
   - "INV-4245 at 2 days overdue: include in control total count (16 total), show on statement, exclude from reminder"
   - "At 58 days overdue: stage is 45-day (not 60-day, because 60-day triggers at 60+ days)"

2. **Clarify the stage table:**
   - Add a column: "Days overdue range: 7-20, 21-34, 35-44, 45-59, 60+"
   - State explicitly: "Use stage names (7-day, 21-day, 35-day, 45-day) in all outputs, never age bands"

3. **Add a validation step in the brief:**
   - "Before creating the index, run these checks: count invoices with days_overdue >= 1 in figures.csv; verify this matches your index count; for Harbourline (C001), verify your stages match step-05-behind-the-screen/work/reminder-list-run-1.md exactly"

4. **Specify index table format more clearly:**
   - "Table 2: for each invoice, show: invoice number, days overdue, stage name (7-day/21-day/35-day/45-day, NOT age bands)"

The brief was good but these changes would make the requirements completely unambiguous.

---

## Check yourself

**Book link:** https://agentfactory.panaversity.org/claude-and-chatgpt-2/case-2-nishas-first-client/check-yourself/

| Domain | Score | To re-read (if under 70%) |
|--------|-------|---------------------------|
| Managing AI Workers | 75% | No re-reading required. Strong understanding of briefs, instructions, and overnight job setup. |
| Knowledge and State | 78% | No re-reading required. Good grasp of what files the worker can reach and memory vs files. |
| Authority and Governance | 82% | No re-reading required. Clear understanding of who signs what and approval processes. |

**Notes:** Completed the Check yourself round on my own without AI help. All domains above 70%.

---

## Reflection

### What I learned

The biggest lesson was that **checking is a skill, not just following steps**. The six morning checks weren't just a checklist - each one taught me something:

1. **Control totals catch counting errors.** The work-checker found INV-4245 was miscounted.
2. **Compare to checked figures, never recompute.** Check 2 compared stages to step 05, not to the policy again.
3. **Edge cases are where mistakes hide.** Check 3 looked at disputed-only, under-7-only, and mixed-age customers.
4. **Tie to known anchors.** Check 4 verified Harbourline's 10,211.79 against my Step 00 total.
5. **Policy claims must be traceable.** Check 5 had me find each quoted section with Ctrl+F.
6. **Letters must never contain what policy forbids.** Check 6 searched for contact names, @, and "bank".

I also learned that **the brief controls everything**. Instruction 3 and 8 showed that the brief must list exact files to use and exclude, because memory isn't reliable. The brief is the worker's only source of truth.

Finally, **a second opinion helps but isn't proof**. The ChatGPT review confused dates (17 Dec instead of 2 Nov) and flagged things that were actually correct. The six checks I did were the real verification.

### What was hard, and how I got past it

**Hard part 1: Writing the brief.** I had to decide which files to include, which to exclude, and how to explain the stage rules. The stage table was especially tricky because the 35-day and 60-day stages don't send the same type of output as the others (35-day = call, 60-day = hold + 45-day letter).

**How I got past it:** I answered the decision questions step by step, then reviewed the brief against the case and policy. I made sure to explicitly exclude the archive files and superseded rules because those were traps in earlier steps.

**Hard part 2: Running the job on free tier.** I couldn't use a cloud project with scheduled tasks, so I had to simulate it by running the job manually in my main project and marking it "simulated: not run unattended."

**How I got past it:** I followed the free-tier guidance in the step README. I did all the same work, just without the actual overnight scheduling. The morning checks were identical.

**Hard part 3: Knowing what to accept from the second opinion.** ChatGPT flagged many problems, but most were based on the wrong date assumption (17 Dec vs 2 Nov).

**How I got past it:** I went through each point and checked it against the brief's requirements and my six morning checks. I rejected anything based on wrong assumptions and accepted only the points that were valid (amounts match, no policy breaches, observation about letter wording).

### What I will learn next on my own

1. **How to write review contracts.** The final assessment showed that Rosa needs a faster check than the full 6-move morning verification. I want to learn how to write a review contract that tells her exactly what to check and how long it should take.

2. **How other organizations handle overnight jobs.** Are there standard practices for checking automated work? What do real finance teams do when their systems generate letters or reports overnight?

3. **Better brief-writing techniques.** I want to study more examples of four-part briefs for complex jobs and learn how to anticipate edge cases before they happen.

4. **Governance for AI Workers.** The final assessment mentioned governance rules - who approves changes, who can override decisions, what happens when the worker is wrong. I want to learn what those rules look like in practice.

5. **How to build validation into the worker itself.** Some of the morning checks (control totals, stage matching) could be automated so Rosa doesn't have to run them manually. I want to learn how to build that into the worker's process.

---

**Step completed:** 17 December 2026  
**Tagged:** milestone-2-done (after step 09)  
**Next step:** Step 08 - Shared Worker
