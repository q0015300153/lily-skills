---
name: lily-status
description: |
  When to use: you want to know where a Palantir Foundry project stands, what to do next, what is unused, or which part a bug comes from.
  What it does: reads the live project, says what is done, in progress and broken, and gives the next steps in order.
---

# lily-status

**Job:** say where the Palantir Foundry project stands and what to do next. This skill changes nothing in Foundry.

## Steps
1. Read the live project: resources, branches, proposals, recent builds and failures.
2. Say what is done, what is in progress, and what is blocked or broken.
3. Give the next steps in the order they must happen.
4. Something is broken? Say which part the evidence points to (data pipeline, logic such as Functions and Actions, or screen such as Workshop) and offer to look into it. Too little evidence → ask what happened, where, and since when.

On request: list the project's resources, or point out the ones nothing uses. Recommend only; never delete.

## Always
- **Look first.** Read the real project this turn before you say anything about it. Never answer from memory. Could not read it → say so. Not proven → say "likely".
- **Look it up.** Unsure how Foundry works? Check Palantir's docs or the platform itself. Still unsure → say "not verified". Never guess.
- **Reply simply.** User's language, everyday words, no skill names: where things stand (2 sentences max), then what to do next (3 numbered steps max). Problems: worst first, 5 max, the rest as "N more — ask". Add detail only when something is broken, risky, or the user asks.
- Link a resource as `:resource[rid]`, only with a RID you read.
