# Diagram registry

Every diagram in this directory is listed here. Agents read this file first.
Add a row in the same change that adds a diagram.

## Flows

| ID | Title | Scope | Status | File |
| --- | --- | --- | --- | --- |
| `flow-visitor-journey` | Visitor journey to contact | site | `approved` | [diagrams/flows/visitor-journey.flow.md](diagrams/flows/visitor-journey.flow.md) |
| `flow-contact-request` | Contact request | contact modal | `approved` | [diagrams/flows/contact-request.flow.md](diagrams/flows/contact-request.flow.md) |

## States

| ID | Subject | Initial state | Status | File |
| --- | --- | --- | --- | --- |
| `state-contact-form` | Contact modal | `Closed` | `approved` | [diagrams/states/contact-form.state.md](diagrams/states/contact-form.state.md) |

## Sequences

| ID | Title | Trigger | Status | File |
| --- | --- | --- | --- | --- |
| `seq-contact-form-submission` | Contact form submission | User submits modal form | `approved` | [diagrams/sequences/contact-form-submission.sequence.md](diagrams/sequences/contact-form-submission.sequence.md) |

## Screens

| ID | Title | Route | Area | Status | File |
| --- | --- | --- | --- | --- | --- |
| `screen-home` | Home | `/` | public | `approved` | [diagrams/screens/home.screen.md](diagrams/screens/home.screen.md) |
| `screen-showcases-trustnet` | TrustNet showcase | `/trustnet.html` | public | `approved` | [diagrams/screens/showcases-trustnet.screen.md](diagrams/screens/showcases-trustnet.screen.md) |
| `screen-blog` | Blog index | `/blog` | public | `approved` | [diagrams/screens/blog.screen.md](diagrams/screens/blog.screen.md) |
