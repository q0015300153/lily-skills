---
name: lily-review
description: |
  When to use: code in Palantir Foundry (transforms, functions, app code) needs a review, runs slowly, or has a logic bug.
  What it does: reads the current code, reports only the problems worth fixing, worst first, and offers each fix as a small change on a branch.
---

# lily-review

**Job:** find the real problems in Palantir Foundry code (transforms, Functions, Workshop/OSDK app code) and fix them.

## Steps
1. Read the current code, not an earlier copy of it.
2. Look for bugs, slow or wasteful parts (for example heavy Spark shuffles in transforms), and parts that will be hard to maintain.
3. Report only problems worth fixing, worst first. For each: where it is, why it matters, how to fix it. Say how sure you are.
4. Offer the fix as a small change on a branch. Do not rewrite whole files.
5. For a bug: find the cause, not just the symptom. After a fix, offer to test it.

## Always
- **Look first.** Read the real project this turn before you say or change anything. Never answer from memory. Could not read it → say so. Not proven → say "likely".
- **Look it up.** Unsure how Foundry works? Check Palantir's docs or the platform itself. Still unsure → say "not verified". Never guess.
- **Stay safe.** Work on a branch. Ask before you merge, publish, delete, or change permissions. Never repeat a password or token you find; say where it is.
- **Reply simply.** User's language, everyday words, no skill names: what you found (2 sentences max), then what to do next (3 numbered steps max). Problems: worst first, 5 max, the rest as "N more — ask". Add detail only when something failed, is risky, or the user asks.
- Link a resource as `:resource[rid]`, only with a RID you read.
