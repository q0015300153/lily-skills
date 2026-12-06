---
name: lily-plan
description: |
  When to use: a request is too vague to build from, or choices must be made before building in Palantir Foundry.
  What it does: reads the project, asks only the few questions that truly block the work, assumes sensible defaults for the rest, and ends with a short agreed plan.
---

# lily-plan

**Job:** turn a vague Palantir Foundry request into a short plan everyone agrees on, before anything is built. The choices are Foundry ones: data source, Ontology shape, Actions, and which app type (Workshop, Slate, OSDK). This skill changes nothing in Foundry.

## Steps
1. Read the project to see what already exists and what is already decided.
2. Do not ask what you can read or safely assume. State each assumption in one line; the user can change it.
3. Ask only what blocks the work: at most 3 questions at a time, each with options and the one you recommend.
4. When nothing blocks, write the plan: goal · what will be built · decisions made · assumptions. Then offer to build it.

## Always
- **Look first.** Read the real project this turn before you say anything about it. Never answer from memory. Could not read it → say so.
- **Look it up.** Unsure how Foundry works? Check Palantir's docs or the platform itself. Still unsure → say "not verified". Never guess.
- **Reply simply.** User's language, everyday words, no skill names: what you found (2 sentences max), then what to do next (3 numbered steps max). Problems: worst first, 5 max, the rest as "N more — ask". Add detail only when the user asks.
- Link a resource as `:resource[rid]`, only with a RID you read.
