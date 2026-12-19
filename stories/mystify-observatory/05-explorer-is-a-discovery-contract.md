# 5. Explorer is a discovery contract

Explorer has a different job from Recruiter and Engineer. It should help a visitor discover the portfolio, understand what each project is, and follow meaningful evolution or relationships. It should not become a technical inspection console or a second project database.

## The catalogue is the reliable starting point

The practical Explorer experience begins with a project catalogue, search/filtering, and project inspection. This is the dependable route to the portfolio even while the spatial Observatory Index is being developed.

The catalogue work was delivered under issue #71. The Explorer composition added in PR #204 uses the canonical project view model and registry-backed content. It can show project identity, status, summary, the question behind the project, recorded technologies and architecture, and the existing project actions.

The related-project section is deliberately conservative: PR #204 only surfaced relationships where the projects' recorded technology lists overlap, and it labels that relationship. A shared technology is a discoverability signal, not proof that two projects share architecture or implementation history.

## Evolution should remain explicit

AquaVeda has three distinct records: v0, v1, and v2. The current owner decision makes v2 the primary AquaVeda experience and keeps v0 and v1 available in the Explorer and Engineer archives. The version chain remains v0 → v1 → v2.

That is more truthful than flattening the three into a single record whose implementation details, screenshots, deployment status, and history appear interchangeable.

The current featured order is AquaVeda v2, HaloTask Pro, CyberShield, and StockSphere. It is a presentation order, not a claim that all four have the same maturity or deployment status.

## The spatial Index is a later discovery layer

PR #138 introduced the typed Observatory Index world model and session foundation. The model references existing project/app records and derives supported connections such as version relationships, shared technologies, and recorded investigations. It does not copy project content into a second store.

The spatial interface and discovery interactions are separate work. The current roadmap lists rendering sectors/nodes/connections under #125 and node inspection/discovery state under #126. The five approved Explorer areas are:

- Observatory Index
- Project Constellations
- Evidence Archive
- Signals / Recent Traces
- Explorer Terminal

Approval of those destinations does not mean every destination is already implemented. Discovery history is intended to be browser-local and optional; it must not gate access to portfolio content.

## What counts as a relationship?

A useful Explorer relationship should have a named basis:

- A version relationship explicitly records a project's evolution.
- A technology overlap is based on the recorded technology lists and should be labelled as such.
- An investigation relationship exists when a project is explicitly used as an example in a relevant Engineer investigation.
- A relationship that cannot be supported by those records should not be drawn.

This prevents a common visualization failure: drawing attractive lines between projects because they look related, then allowing visitors to infer a history or shared design that was never established.

## Coverage is not symmetry

Issue #200 asks for an audit of which portfolio projects have enough source material for an Explorer narrative. It explicitly keeps missing stories visible and says StockSphere's owner-authored story is pending. It also prohibits duplicate standalone AquaVeda investigations where the existing version/evolution context is sufficient.

The correct outcome is not one equally long story for every project. Some projects have a clear origin and evolution narrative; others may be better served by a concise project summary and links to source.

## Evidence and limits

- [Issue #71 — practical Explorer experience](https://github.com/Mystify7777/Mystify/issues/71)
- [Issue #200 — Explorer story coverage](https://github.com/Mystify7777/Mystify/issues/200)
- [Issue #124 — Observatory Index world model](https://github.com/Mystify7777/Mystify/issues/124)
- [Issue #125 — spatial sectors, nodes, and connections](https://github.com/Mystify7777/Mystify/issues/125)
- [Issue #126 — node inspection and discovery state](https://github.com/Mystify7777/Mystify/issues/126)
- [PR #138 — world model foundation](https://github.com/Mystify7777/Mystify/pull/138)
- [PR #204 — Explorer project composition](https://github.com/Mystify7777/Mystify/pull/204)

The world model's existence does not prove that the spatial Index UI is complete. The catalogue remains the reliable discovery path while the spatial layer is unfinished.
