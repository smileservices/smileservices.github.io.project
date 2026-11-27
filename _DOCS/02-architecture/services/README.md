# services

One document per build component. Each document states its **ownership
boundary**: what it owns, what it explicitly does not own, and how other
components interact with it.

In this project "service" means a stage of the static publishing pipeline, not a
long-running network service.

## Components

| Component | Doc | Owns |
|---|---|---|
| Pelican build | [`pelican-build.md`](pelican-build.md) | Turning content + theme into `output/` |
| Theme (templates + static) | [`theme.md`](theme.md) | Rendered HTML structure and static assets |
| SCSS pipeline | [`scss-pipeline.md`](scss-pipeline.md) | Compiled CSS in the theme |
| Content sources | [`content-sources.md`](content-sources.md) | Pages and blog Markdown |
| Hosting | [`hosting.md`](hosting.md) | Serving `output/` at the origin |

## Template

```markdown
# <component name>

## Responsibility
What this component is responsible for, in one paragraph.

## Owns
- <data / behaviour this component is the source of truth for>

## Does NOT own
- <things other components own; link to them>

## Interfaces
| Interface | Direction | Contract |
|---|---|---|
| <command/file/submodule> | in/out | <doc or link> |

## Failure and scaling notes
- <what happens when it fails; how it scales>

## Open questions
- [ ] <Unresolved decision.>
```

## Rules

- A component doc must be enough for an agent to decide whether a change belongs
  here.
- Cross-component edits that bypass a documented ownership boundary are an
  architecture violation.
- Keep this list in sync with the pipeline diagram in the parent README.
