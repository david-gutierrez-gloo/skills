# Skills

Agent skills for coding work. Each one is a `SKILL.md` that Claude Code, Codex, Cursor and other agents can load.

| Skill | What it does |
| --- | --- |
| [mikado](skills/mikado/SKILL.md) | Before a change with two or more connected parts, the agent draws what uses what, marks each part new, changed or removed, orders the commits from the picture, and puts it in the PR. |
| [cold-read](skills/cold-read/SKILL.md) | A fresh agent reads only the diff and says what the change does; a judge grades the PR description against that account and lists what it leaves out. |

## Install

```sh
npx skills add david-gutierrez-gloo/skills
```

One skill only:

```sh
npx skills add david-gutierrez-gloo/skills --skill mikado
```

Update later with `npx skills update`. Without the CLI, copy a skill's folder to wherever your agent reads skills (for Claude Code, `~/.claude/skills/<name>/`).

## Mikado

Green is new, blue is changed, red dashed is removed. A thick arrow is a dependency the change creates, a dotted one a dependency it ends, a thin one was already there.

```mermaid
flowchart TD
  checkout[Checkout page] ==> price[PriceFormatter]
  cart[Cart page] ==> price
  cart -. removed .-> own[Cart's own formatter]
  price --> money[Money helper]
  email[Invoice email] --> money
  classDef added fill:#2e7d32,stroke:#1b5e20,color:#fff
  classDef changed fill:#1565c0,stroke:#0d47a1,color:#fff
  classDef removed fill:transparent,stroke:#c62828,stroke-dasharray:5 4
  class price added
  class checkout,cart changed
  class own removed
```

The graph is plain Mermaid text, so GitHub and Linear draw it from the same block with nothing to install. The name comes from the [Mikado method](https://understandlegacycode.com/blog/a-process-to-do-safe-changes-in-a-complex-codebase/) for changing tangled code in small safe steps.

## Cold read

A PR description is the author's claim about the change. A cold reader sees only the diff, so the gaps between its account and the description are the things a reviewer would otherwise miss. Based on [Cold read](https://jonathannen.com/cold-read/) by Jonathan Nen.
