---
name: mikado
description: "Dependency graph for a multi-part change (refactor, migration, upgrade, cutover, feature with shared pieces): draw what depends on what, mark each part new, changed or removed, order the commits and PRs from the picture, and publish it in the PR."
---

# Mikado

One picture of a change: its **parts**, what depends on what, and which parts are new, changed, or removed. Draw it before the work, keep it true while working, and publish it with the PR. The picture decides the order of work and where commits and PRs split.

Use it when a change touches two or more parts that depend on each other. A change with one part has nothing to draw; take the direct route.

## The graph

A part is something a reviewer would name: a component, module, table, route, job, workflow, config. Group files into parts; leave file lists to the diff. Include an untouched part only when the picture cannot be read without it.

An arrow `A --> B` reads "A uses B".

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

| Mark | Meaning |
| --- | --- |
| `added` (green) | a part this change creates |
| `changed` (blue) | an existing part this change edits |
| `removed` (red, dashed) | a part this change deletes |
| no class | untouched, shown for context |
| `==>` thick arrow | a dependency this change creates |
| `-. removed .->` dotted arrow | a dependency this change ends |
| `-->` thin arrow | a dependency that was there and stays |

Keep these class names, colours and arrow styles in every graph, and put a one-line legend above the diagram wherever it is published.

The graph lives in one Markdown file per goal, outside the tracked tree and shared by every worktree of the repo, with an `## Order` checklist under the diagram:

```sh
f="$(git rev-parse --git-common-dir)/mikado/<goal-slug>.md"
```

## Steps

1. **Read, then list the parts.** Ten minutes in the code before drawing: what the change adds, edits and deletes, and who uses each of those today (find references, search for imports). Read the issue's comments too; an issue title is weak evidence of how much is left to do.
2. **Draw the graph** with every part marked and every arrow styled as above.
   - Done when each added, changed and removed part of the planned change is a node, and each node's users inside the change have an arrow to it.
3. **Write the order** under the diagram, one line per commit:
   - A part that others will use comes before its users: the shared part first, then each adopter.
   - A part being removed comes after its last user is moved off it.
   - Two lines with no path between them in the graph can run side by side; mark them `parallel`.
   - Lines that can ship alone become their own PR, lowest in the stack first.

   For the graph above: add `PriceFormatter`; move the checkout page and the cart page onto it (parallel); delete the cart's own formatter.
4. **Work the order**, one line per commit, each on green checks. Tick the line and note the SHA.
   - **Make red possible first.** Name what a wrong version of this change would break and confirm one check fails for it (break it on purpose once, revert). Types and lint stay green through most refactors, so a move meant to keep behavior needs a differential: capture the old output on fixed inputs, compare after each commit. Keep that scratch harness in a gitignored folder.
   - **A dependency the graph missed** shows up as a step that cannot go green without touching a part outside its line. Return the tree to the last green commit, add the part and its arrows to the graph, put it earlier in the order, and continue. In a dedicated worktree, `git stash push --include-untracked -m "mikado <goal-slug>: <line>"` does the return and keeps the diff.
5. **True the graph to the diff** before publishing: compare its nodes with `git diff --name-status <base>...HEAD`. Every added, changed or deleted file belongs to a node with the matching mark, and every node marked added, changed or removed has files in the diff. In a stack, run this check against the whole stack (`<base of the lowest PR>...<head of the top PR>`), and check each PR's named nodes against that PR's own diff.
6. **Publish it where people look.** Paste the legend sentence and the Mermaid block, unchanged, under a "What changes" heading in the PR description and in the tracking issue. GitHub and Linear both draw Mermaid from a fenced `mermaid` block. In a stack, each PR shows the whole graph, with a sentence naming the nodes that PR covers.

   Legend sentence: "Green is new, blue is changed, red dashed is removed. A thick arrow is a dependency this change creates, a dotted one a dependency it ends, a thin one was already there. An arrow reads 'uses'."
7. **Hand off** with the graph and one line of counts: parts added, changed, removed; dependencies created and ended; commits and PRs; parts the first drawing missed.

Done when the order's last line is ticked on green checks, the graph matches the diff, and it is in every PR of the change.
