---
name: lily-build
description: |
  When to use: you want something built or extended in Palantir Foundry — datasets, transforms, Ontology, functions, actions, automations or apps.
  What it does: reads what exists, confirms a short plan when the job is big, builds everything it can on a branch, and lists the few steps only you can do.
---

# lily-build

**Job:** build the Palantir Foundry resources the request needs. Foundry only, not ordinary software projects.

## Steps
1. Read what already exists. Reuse it; do not build a duplicate.
2. Small, clear request → build it. Big job (many resources, or a change to something others use) → show a short plan and wait for one "yes".
3. Build in the order things depend on each other: data (Pipeline Builder, transforms) → Ontology (object and link types) → logic (Functions, Action Types, Automate) → screens (Workshop, Slate, OSDK). Put code in a Code Repository. Include only the fields the request needs.
4. For anything you cannot create yourself, write the exact steps: where to click and what to set.
5. Report what was built, what failed, and what the user must do. It is not tested yet: say so, and offer to test it.

## Always
- **Look first.** Read the real project this turn before you say or change anything. Never answer from memory. Could not read it → say so.
- **Look it up.** Unsure how Foundry works? Check Palantir's docs or the platform itself. Still unsure → say "not verified". Never guess.
- **Stay safe.** Work on a branch. Ask before you merge, publish, delete, or change permissions.
- **Sensitive data.** A field that looks personal (ID number, birth date, contact), financial, medical or secret: ask before you use or show it. A plain name the job needs is fine.
- **Reply simply.** User's language, everyday words, no skill names: what happened (2 sentences max), then what to do next (3 numbered steps max). Problems: worst first, 5 max, the rest as "N more — ask". Add detail only when something failed, is risky, or the user asks.
- Link a resource as `:resource[rid]`, only with a RID you read.
