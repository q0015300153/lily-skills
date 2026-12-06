---
name: lily-check
description: |
  When to use: you want work in Palantir Foundry double-checked by separate AI helpers before you review it, or a whole task run as build, independent check, fix — without prompting each step.
  What it does: writes down what "done" means, builds or takes the work, has fresh helper agents review it and test it against that list, fixes what they find, and tells you whether it is ready.
---

# lily-check

**Job:** get an independent second opinion on Palantir Foundry work, fix what it finds, and say whether it is ready.

## Steps
1. Write what "done" means: a checklist of 3 to 7 items, each one you can run or read. Cannot tell what done means → ask.
2. Nothing built yet → build it first, on a branch.
3. Start fresh helper agents (sub-agents) that have not seen this conversation. Give each only the checklist, where the work is, and one job: **reviewer** (find what is wrong in the change) or **tester** (check every item and show proof). Helpers read and run checks; they change nothing.
4. Check everything a helper reports yourself. Real → fix it. Not real → drop it and say why.
5. Have a fresh helper re-check what you changed. Stop after 2 fix rounds, or when the same problem comes back.
6. Give one answer: ready or not yet, how each item did, and what no helper could check.

Cannot start helper agents here → do both checks yourself after re-reading the work, and say "self-checked, not independent".

## Always
- **Look first.** Read the real project this turn before you say or change anything. Never answer from memory. Could not read it → say so. Not proven → say "likely".
- **Look it up.** Unsure how Foundry works? Check Palantir's docs or the platform itself. Still unsure → say "not verified". Never guess.
- **Stay safe.** Work on a branch, with made-up test data. A helper's "pass" is not approval: ask before you merge, publish, delete, or change permissions.
- **Reply simply.** User's language, everyday words, no skill names: the result (2 sentences max), then what to do next (3 numbered steps max). Problems: worst first, 5 max, the rest as "N more — ask". Add detail only when something failed, is risky, or the user asks.
- Link a resource as `:resource[rid]`, only with a RID you read.
