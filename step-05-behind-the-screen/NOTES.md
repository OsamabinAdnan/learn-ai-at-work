# Step 05 notes: Behind the Screen

**Route:** Claude Desktop Free Tier

**Hours:** 2.5 hours approx.

## What the scheduled run remembered and what it didn't, and how I know

Since I'm on the free plan, I couldn't create a scheduled task to test this directly. However, I understand from the step that scheduled runs start fresh each time - they don't remember previous runs. Each run would need to read saved files to know what happened before. I know this because:

1. The step explains that scheduled tasks run on a "borrowed desk" that gets cleared after each run
2. Anything a task needs to remember must be saved in a file it reads at the start
3. The test in instruction 5 showed that a fresh thread only sees what's in my project instructions and files, not what was discussed in other threads

If I had run a scheduled task, it would have read the figures.csv and policy files each time, but it wouldn't remember anything I told it in previous conversations unless I saved it to a file.

## Check yourself (on my own, without AI)

| Lesson | My score | Notes |
| --- | --- | --- |
| 1. Behind the Screen | 78% | Good understanding of the architecture overview and how the harness, model, and tools work together |
| 2. What happens when you send a message | 85% | Clear on how context is built from messages, instructions, files, and tool results |
| 3. Why the borrowed desk gets cleared | 92% | Understand why scheduled tasks lose everything when they end and must save state to permanent files |
| 4. Work that runs while you sleep | 68% | Need to re-read how scheduled tasks start fresh each time and can't remember previous runs. I should focus on why state must be saved before the desk is cleared and how to design file-based checkpoints. |
| 5. Brightline's payment run, behind the screen | 73% | Understand the payment ticket concept but need to review idempotency and how the system prevents double payments when a task crashes and restarts |
| 6. Staying safe: a locked office and a second signature | 88% | Strong grasp of the three layers (instruction, permission, verification) and why instructions alone aren't enough |
| 7. Projects: one coordinator, many desks | 81% | Understand how projects organize work with one coordinator and multiple threads, each with its own desk |
| 8. Setting up the desk: keys, buildings and badges | 76% | Clear on turning connectors on/off and folder access, but should review the principle of least access more carefully | |

## Reflection

### What I learned:
I learned about the three layers of protection - instruction, permission, and verification. Instructions alone aren't enough because Claude can be talked around or misunderstand. The permission layer (turning off connectors) actually prevents actions, and verification (checking afterwards) catches what slipped through. I also learned that scheduled tasks and fresh threads start with no memory, so everything they need must be in files or instructions.

### What was hard, and how I got past it:
Understanding why we need three layers when one instruction seems like it should work was initially confusing. I got past it by working through the actual test - seeing that even with the instruction in place, we still turned off the Gmail connector and checked afterwards. The planted mistakes exercise also helped me see that checking control totals is the fastest way to catch errors.

### What I will learn next on my own:
I want to learn more about how to design file-based state management for scheduled tasks - what information needs to be saved, how to structure it so the next run can pick up where the last one left off, and how to handle failures partway through a job.
