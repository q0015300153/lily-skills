# Lily Skills — Simple Helpers for Palantir Foundry

9 small Claude Code Skills for a Palantir Foundry project: plan, build, check, test and document. Each skill does one job, has a name that says what it does, and is short enough to read in a minute. Each one works on its own.

**English** | [繁體中文](./README.zh-TW.md)

---

## Prerequisites

- For use in AI FDE environments
- [Claude Code](https://claude.ai/code) CLI installed
- A Palantir Foundry environment
- Basic familiarity with Foundry (you know what a dataset and an Object Type are)

---

## Installation

**Install or update — one line, no questions asked** (run it again any time to get the latest version):

```bash
npx skills add github:q0015300153/lily-skills -g -a claude-code -s '*' -y
```

Installs every skill for Claude Code, user-level (`-g`), without prompts (`-y`).

**Step by step**:

```bash
npx skills add github:q0015300153/lily-skills
```

**Verify** the installation:

```bash
npx skills list
```

All 9 `lily-*` skills should appear in the output.

**Update** to the latest version:

```bash
npx skills update lily-skills
```

**Remove:**

```bash
npx skills remove lily-skills
```

**Alternative — manual clone:**

```bash
git clone https://github.com/q0015300153/lily-skills.git
```

Then paste the content of any `skills/<skill-name>/SKILL.md` into your Foundry AIP Logic / Chatbot Studio system prompt configuration.

---

## Skills

| Skill | Name | Use it when you want to… | What it does |
|---|---|---|---|
| `lily-plan` | Plan | turn a vague idea into something buildable | Reads the project, asks only the few questions that block the work, and ends with a short agreed plan. |
| `lily-status` | Status | know where the project stands | Says what is done, in progress and broken, and gives the next steps in order. Also says whether a bug comes from the data, code or screen. |
| `lily-build` | Build | get something built | Builds datasets, transforms, Ontology, functions, actions and apps on a branch, and lists the few steps only you can do. |
| `lily-data` | Data | trust your data | Finds bad data, adds checks that block it, and says who should be allowed to see sensitive fields. |
| `lily-review` | Review | improve your code | Reports only the problems worth fixing, worst first, each with a small fix. |
| `lily-ui` | UI | build or fix a screen | Builds Workshop, Slate and OSDK screens, including the empty, loading and error cases. |
| `lily-test` | Test | know it is safe to release | Writes tests that try to break the work, runs them, and says ready or not yet. |
| `lily-check` | Check | have separate AI helpers double-check the work | Writes down what "done" means, has fresh helper agents review and test the work against it, fixes what they find, and says ready or not yet. |
| `lily-docs` | Docs | explain or hand over the project | Writes a short document, diagram or user guide, and records fixed bugs. |

---

## Which one do I use?

```mermaid
flowchart TD
    S["Status<br/>Where are we?"] --> P["Plan<br/>What do we build?"]
    P --> B["Build<br/>Build it"]

    B --> D["Data<br/>Is the data clean and safe?"]
    B --> R["Review<br/>Is the code good?"]
    B --> U["UI<br/>Are the screens right?"]

    D --> C["Check<br/>Independent second opinion"]
    R --> C
    U --> C
    C --> T["Test<br/>Try to break it"]

    T --> O["Docs<br/>Write it down"]
```

Not sure where to start? Use `lily-status`.

Want it built and double-checked in one go? Use `lily-check`: it runs build → independent check → fix by itself, and tells you whether the result is ready.

---

## When something breaks

```mermaid
flowchart TD
    S["Status<br/>Which part is broken?"] -->|Data| D["Data"]
    S -->|Code| R["Review"]
    S -->|Screen| U["UI"]
    D --> T["Test<br/>Confirm the fix"]
    R --> T
    U --> T
    T --> O["Docs<br/>Record what broke and why"]
```

---

## How every skill behaves

- **Looks first.** It reads the real project before it says or changes anything. It never answers from memory.
- **Looks things up.** The skills carry no Foundry manual. When the AI needs to know how a feature works, it checks Palantir's official docs or the platform itself — and says "not verified" instead of guessing.
- **Stays safe.** Changes go on a branch. It asks before it merges, publishes, deletes or changes permissions, and, when it works with data or screens, before it uses or shows a field that looks sensitive.
- **Replies simply.** Your language, everyday words: what happened in at most 2 sentences, then at most 3 numbered next steps. Problems come worst first, at most 5, the rest as "N more — ask". Detail only when something failed, is risky, or you ask.
- **Suggests, never chains.** A skill may suggest the next one; it does not start it for you. Only `lily-check` starts helpers of its own; they read and run checks and change nothing, and `lily-check` itself may build and fix.

---

## Lily and EVE

Lily is the small edition of **[EVE Skills](https://github.com/q0015300153/eve-skills)**. Same 9 jobs, far fewer rules.

| | Lily | EVE |
|---|---|---|
| Names | Plain words (`lily-build`) | Code names (`eve-genesis`) |
| Size | About 15 KB for all 9 skills | About 155 KB for all 9 skills |
| Foundry knowledge | Looked up when needed | Written into each skill |
| Reports | Plain text, no fixed labels | Fixed labelled sections and written records |
| Good for | Everyday work, new users, low token cost | Strict, auditable delivery |

| Lily | EVE |
|---|---|
| `lily-plan` | `eve-interrogator` |
| `lily-status` | `eve-overseer` |
| `lily-build` | `eve-genesis` |
| `lily-data` | `eve-purifier` |
| `lily-review` | `eve-inquisitor` |
| `lily-ui` | `eve-weaver` |
| `lily-test` | `eve-validator` |
| `lily-check` | `eve-tribunal` |
| `lily-docs` | `eve-archivist` |

---

## Contributing

Pull requests are welcome. Each skill is one file, `skills/<skill-name>/SKILL.md`, and must stay short: one job, plain words, no Foundry manual.

---

## License

[MIT](./LICENSE)
