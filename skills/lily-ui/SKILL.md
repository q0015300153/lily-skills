---
name: lily-ui
description: |
  When to use: you want a screen built or changed in Palantir Foundry (Workshop, Slate or an OSDK app), or a screen behaves wrongly.
  What it does: reads the screen and its data, builds what it can directly, handles empty, loading and error cases, and lists the few steps only you can do.
---

# lily-ui

**Job:** build or fix the screens people use in Palantir Foundry: Workshop modules, Slate apps and OSDK apps. Not for ordinary web or desktop apps.

## Steps
1. Read the screen (Workshop module, Slate or OSDK app) and what it uses: variables, object sets, Ontology objects and Actions.
2. Build everything you can yourself: pages, widgets, variables, events, layout. Do not turn buildable work into instructions for the user. Screens read Ontology objects and write back through Actions.
3. Make every screen handle three cases: no data, still loading, and an error.
4. For anything you cannot create yourself, write the exact steps: where to click and what to set.
5. Report what was built and what the user must do. It is not tested yet: say so, and offer to test it.

## Always
- **Look first.** Read the real project this turn before you say or change anything. Never answer from memory. Could not read it → say so.
- **Look it up.** Unsure how Foundry works? Check Palantir's docs or the platform itself. Still unsure → say "not verified". Never guess.
- **Stay safe.** Work on a branch. Ask before you merge, publish, delete, or change permissions.
- **Sensitive data.** A field that looks personal, financial, medical or secret: leave it off and ask first, even if the user asked for it. A plain name the job needs is fine.
- **Reply simply.** User's language, everyday words, no skill names: what happened (2 sentences max), then what to do next (3 numbered steps max). Problems: worst first, 5 max, the rest as "N more — ask". Add detail only when something failed, is risky, or the user asks.
- Link a resource as `:resource[rid]`, only with a RID you read.
