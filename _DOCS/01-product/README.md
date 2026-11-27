# 01-product — diagramming

Mermaid-in-Markdown diagrams describing visitor flows, UI states, and the one
non-obvious network exchange (the contact form). The audience is both humans and
coding agents: every diagram is paired with a table that says the same thing in
machine-readable form, so an agent never has to parse Mermaid syntax to
understand the project.

This is a static marketing site, so the product surface is small: a homepage, a
showcase page, a blog, and a contact modal.

## Layout

```text
01-product/
├── AGENTS.md                  # contract agents read first
├── README.md                  # this file
├── index.md                   # registry of every diagram
├── templates/
│   ├── flow.template.md       # visitor flows    (flowchart TD)
│   ├── screen.template.md     # pages/UI         (sections + copy)
│   ├── state.template.md      # UI states        (stateDiagram-v2)
│   └── sequence.template.md   # interactions     (sequenceDiagram)
├── core/                      # use cases, actors, site model
└── diagrams/
    ├── flows/                 # <slug>.flow.md
    ├── states/                # <slug>.state.md
    ├── sequences/             # <slug>.sequence.md
    └── screens/               # <slug>.screen.md
```

## The four diagram types

| Type | Answers | Mermaid | When to reach for it |
| --- | --- | --- | --- |
| **flow** | "What does the visitor do, and in what order?" | `flowchart TD` | Discovering content, evaluating the agency, making contact |
| **state** | "What can this UI component *be*, and how does it change?" | `stateDiagram-v2` | Contact modal, form submission lifecycle |
| **sequence** | "Who calls whom, with what, in what order?" | `sequenceDiagram` | Contact form → Formspree → inbox |
| **screen** | "What is on this page and what does each action do?" | — | Home, showcases, blog, article |

A rough rule: one flow per visitor goal, one state diagram per stateful UI
entity, one sequence per non-obvious hop inside a flow. Start with the flow —
the others expand its steps.

## Conventions

- **Filenames** — `<slug>.<type>.md`, kebab-case slug, e.g.
  `contact-request.flow.md`.
- **IDs** — `flow-<slug>`, `state-<slug>`, `seq-<slug>`, `screen-<slug>`.
  Unique repo-wide; cross-references in frontmatter point at them.
- **One diagram per file.** If you want two, you want two files.
- **Node/state IDs in the diagram must match the dictionary table.** The
  diagram is the picture; the table is the truth.
- **Labels stay short.** Detail belongs in the table, not in the node.
- **Quote every label** — `F1["Step one"]` — so punctuation cannot break parsing.
- **Frontmatter is required** and its `status` field is honest: `draft` means do
  not implement against it yet.
- **Register new diagrams in `index.md`** in the same commit.

## Making a new diagram

```sh
cp templates/flow.template.md diagrams/flows/<slug>.flow.md
```

Then fill the frontmatter, draw, fill the dictionary table, and add the row to
`index.md`. Replace every `<placeholder>` and delete the HTML comments as you
go — a leftover `<slug>` is a bug.

## Rendering

No build step is required for the common cases:

- **VS Code** — Markdown Preview Mermaid Support, then `Cmd+Shift+V`.
- **GitHub / GitLab** — Mermaid in fenced blocks renders natively.
- **Obsidian** — renders natively.

For static exports (docs, slides, PR attachments):

```sh
npx -y @mermaid-js/mermaid-cli -i diagrams/flows/<slug>.flow.md -o out/<slug>.svg
```

## Rollout order

1. Skeleton (this template).
2. First flow — the visitor journey to making contact.
3. First state diagram — the contact form submission lifecycle.
4. Sequences on demand — only where the contract is genuinely unclear.
5. Screens — once the flow and the template exist.
