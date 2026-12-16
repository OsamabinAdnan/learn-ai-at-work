# Step 06 notes: A Second Opinion and the Human Check

Route: Full route
Hours: in class 0 · at home 4 · total 4

## Questions for discussion

**1. What did the Claude rounds catch, what did the second reviewer catch, and what did you catch that neither AI found?**

See "What each reviewer caught" section below for specifics. The Claude reviewer improved the summary over three rounds (grades went from 2,2,3,2,2 to 2,2,3,3,3), adding row references and moving the policy action earlier. The second reviewer (fresh Claude chat) caught three real issues: missing credit limit information, incomplete sources citation, and misleading Owner notification statement. I caught that all figures matched the step 04 checked file exactly, that Harbourline's credit limit (25,000) was in customers.csv row 2, and that every policy claim traced to version 4.0 of the policy.

**2. If a figure is wrong but both AIs say it's right, whose fault is that?**

It's my fault - the person who signed off on it. AIs give opinions, not verification. If I rely on two AIs agreeing instead of checking the source myself, and the figure is wrong, I'm the one who failed to do the check. Rosa would sign the bank summary, so Rosa is responsible for every figure in it being right. That's why the human check always comes last and is never skipped. Two AIs can make the same mistake or misread the same file.

**3. When is it safe to skip the human check?**

Never. This step taught me that AI reviews and grades are opinions about quality and structure, not verification of facts. Even when both Claude and the second reviewer agreed on something, I still had to open the source files and find each figure myself. That's the only way to know a figure is right. An AI can say "this looks correct" but only I can say "I found this exact number in row 2 of the source file." The fact-check list makes it faster, but it doesn't replace actually doing it.

**4. Would the method work if Nisha used only Claude, with no second AI?**

It would work but catch less. In our work, the Claude reviewer focused on structure and improved the citations, but the second reviewer (fresh Claude chat) caught that the credit limit information was completely missing - something the first reviewer never noticed after three rounds. Each reviewer has blind spots. Using only Claude means you get one set of eyes, not two. The second opinion doesn't prove anything is right, but it shows you what to look at. Without it, some gaps would go straight to the human check without being caught earlier.

**5. Why write the goal before the first draft?**

Because without a goal, a grade means nothing. We wrote goal.md with five criteria before Claude drafted anything, so each round could measure against the same standard. If I write the goal after seeing the draft, I might shape the goal around what Claude already wrote instead of what the bank actually needs. The goal in step 06 stayed fixed through all three rounds - that's what made the grades (2,2,3,2,2 → 2,2,3,3,3) meaningful. Each round improved toward the same target.

**6. How many rounds is too many?**

Based on this step, we did three rounds and stopped when grades leveled off at 2,2,3,3,3. More rounds after that would polish writing but not fix facts. I'd say stop after three rounds, or when the grade stops improving for two rounds in a row, whichever comes first. After that, more rounds just rearrange words - they don't add missing information or catch wrong figures. The book says rounds tend to polish writing, not fix facts, and I saw that: Round 3 removed duplicate text but didn't change any grades. That was the signal to stop and move to the second opinion and human check.

## What each reviewer caught

**Claude reviewer (rounds):**
In Round 2, the Claude reviewer caught that the summary lacked row references, making figures harder to verify. It also noticed the policy action came too late. The grades improved from 2,2,3,2,2 to 2,2,3,3,3 after adding "figures.csv rows 2–16" citations to the tables and moving the hold rule explanation earlier.

**Second reviewer (fresh Claude chat):**
The second reviewer caught that Harbourline's credit limit (25,000) and usage percentage (40.85%) were missing from the summary, even though this information was available in customers.csv row 2. This was crucial information the bank would need to assess the exposure. The second reviewer also caught that customers.csv wasn't listed in the Sources line, even though the goal.md listed it as a required source.

**Me (human check):**
I verified every figure in fact-check.md by checking them against the step 04 checked figures and the source files. I confirmed that the disputed invoice (INV-4199, 1,084.06, 33 days overdue) was correctly shown separately and not included in the overdue bands. I also verified that the Owner notification requirement definitely applies to Harbourline because their credit limit (25,000) is above the 10,000 threshold stated in policy section 4.3.

## Check yourself (on my own, without AI)

| Lesson | My score | Notes |
| --- | --- | --- |
| 1. Case 1: Nisha's AI Team | 60% | Need to re-read: Case 1 overview and all subsections. I should focus on how the writer and reviewer roles are separated, and why each round needs an independent grade. The concept of keeping rounds honest by not letting the writer see its own grades needs more attention. |
| 2. Steps 1 to 3: Claude writes and grades its own work | 77% | Good understanding of the draft-grade-improve cycle and why the goal must be written first. Clear on when to stop rounds (when grades level off or after three rounds). |
| 3. Steps 4 to 6: a second opinion and the human check | 82% | Strong grasp of why a second AI catches different things and why the human check is never skipped. Understand that two AIs agreeing doesn't prove facts are correct. |
| 4. How the Panaversity team works, "How do you keep the rounds honest?" | 73% | Understand what each grade means (1=not yet, 2=meets, 3=exceeds) and that a fixed goal keeps rounds honest. Clear on why a failed check outweighs any grade. |
| 5. Lab: take Nisha's method to 2.0 | 66% | Need to re-read: The lab section. I should review the practical application of the method and how to structure the goal with specific criteria. Need to focus on what makes a criterion measurable and how to decide when each grade level is earned. |


## Reflection

- What I learned: I learned the Dr. Gilsdorf method - improving work through multiple rounds with separate writer and reviewer roles, then getting a second opinion from a different AI. The key insight was that each reviewer catches different things: Claude's rounds improved the structure and added row references, the second reviewer caught the missing credit limit information, and I caught things during human verification that both AIs missed. I also learned that a grade is just an opinion - two AIs can agree and both be wrong. The only real check is a human tracing each fact back to its source. The sixth project rule (fact-check lists) made verification much faster.

- What was hard, and how I got past it: The hardest part was understanding that verification is different from improvement. Early on, I thought if Claude graded the summary and it passed checks, that meant the figures were correct. But I learned that checking figures means I personally open the source file and find each number - not asking the AI if it's right. Working on the free plan without threads meant using separate chats, which required more manual coordination. I got past it by following the step's structure carefully and keeping the fact-check list as my central document.

- What I will learn next on my own: I want to explore how to make fact-check lists even more efficient for my own work. I'll also look into how the method works for overnight jobs (Step 07) where the work happens while I'm not watching. I'm curious about when to use more rounds versus when to stop and move to human checking - finding that balance for different types of work.
