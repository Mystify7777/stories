# Mystify Observatory: A Portfolio That Became an Observatory

**Story status:** Development-stage engineering book; source material for future investigations  
**Source repository:** [Mystify7777/Mystify](https://github.com/Mystify7777/Mystify)  
**Reviewed source revision:** [`916390409c02735f0ca2f1b40b298676633ab62f`](https://github.com/Mystify7777/Mystify/commit/916390409c02735f0ca2f1b40b298676633ab62f)  
**Review date:** 2026-12-20  
**Product status:** Active development; not deployed as a public production portfolio at this review boundary

Mystify Observatory is a portfolio website presented as an interactive observatory environment. Its central engineering problem is not how to build a desktop simulation. It is how to make one body of portfolio work readable in three different ways without duplicating facts, losing visitor context, or pretending that planned capabilities already exist.

Recruiter, Explorer, and Engineer are three perspectives over shared project content. Recruiter should make a fast, evidence-backed evaluation possible. Explorer should make the portfolio discoverable. Engineer should make the reasoning behind implementation inspectable. The Observatory shell supplies the shared navigation and application environment around those experiences.

This book follows that product and implementation evolution. It covers the decisions that shaped the shell, project presentation, discovery model, evidence surfaces, and visitor state. It does not attempt to turn every merged pull request into a chapter. Small implementation details appear where they explain a larger design choice.

## Evidence boundary

The primary implementation reference is master at `916390409c02735f0ca2f1b40b298676633ab62f`, the merge commit for PR #241 on 20 December 2026. The review also inspected the current product brief, relevant issues, selected merged PRs and patches, the locked wireframe PDF, and the Stories repository's existing documentation standards.

The evidence classes used throughout are:

- **Implemented at reviewed revision:** the source at the pinned Mystify revision contains the behavior or data described.
- **Merged implementation record:** a merged PR records the change and, where stated, the checks its author ran.
- **Owner-confirmed product decision:** an issue or brief records an explicit product direction. It is not by itself proof that the implementation is complete.
- **Open work:** an issue remains open or an acceptance item is explicitly outstanding.
- **Unverified:** the available source and records do not establish the claim. This includes production health, real visitor outcomes, and any test suite not rerun during this documentation pass.

This writing pass inspected repository files and PR/issue records. It did **not** execute the current test suite, type-check, lint, build, accessibility audit, or deployed browser smoke test. Historical check results are attributed to their PR records rather than presented as fresh verification.

## Contents

1. [The portfolio came before the Observatory](01-the-portfolio-came-before-the-observatory.md)
2. [One project, three readings](02-one-project-three-readings.md)
3. [A window is a stateful application](03-a-window-is-a-stateful-application.md)
4. [The Engine Room starts with a question](04-the-engine-room-starts-with-a-question.md)
5. [Explorer is a discovery contract](05-explorer-is-a-discovery-contract.md)
6. [Recruiter is an evidence interface](06-recruiter-is-an-evidence-interface.md)
7. [The shell must get out of the way](07-the-shell-must-get-out-of-the-way.md)
8. [What the current master does and does not prove](08-what-current-master-does-and-does-not-prove.md)
9. [Investigation coverage and the next useful questions](09-investigation-coverage-and-next-useful-questions.md)
10. [The visitor owns the state](10-the-visitor-owns-the-state.md)
11. [A map you can check](11-a-map-you-can-check.md)
12. [The portfolio is not release-ready yet](12-the-portfolio-is-not-release-ready-yet.md)
13. [The investigations we have not written](13-the-investigations-we-have-not-written.md)
14. [The Observatory Index is not the catalogue](14-the-observatory-index-is-not-the-catalogue.md)
15. [Deferred by design](15-deferred-by-design.md)

## System at a glance

```mermaid
flowchart TD
  V[Visitor] --> G[Gateway and mode selection]
  G --> R[Recruiter]
  G --> E[Explorer]
  G --> N[Engineer]
  R --> P[Shared Projects and project facts]
  E --> P
  N --> P
  N --> ER[Engine Room investigations]
  P --> D[Project detail and launch actions]
  S[Observatory shell] --> G
  S --> R
  S --> E
  S --> N
  S --> P
  S --> ER
  S --> W[Window, dock, status and notification state]
```

The diagram is a product-level map, not a runtime topology. The shell is shared; the modes are different compositions; project facts remain canonical. The Engine Room is a technical inspection surface, not a telemetry service.

## The central thread

The Observatory repeatedly makes the same choice at different layers: keep authority in one place, then let presentation adapt around it.

- Project facts are shared; the modes decide how much and how quickly to show.
- The shell owns app registration, window lifecycle, and shared visitor state; individual applications do not each invent their own window system.
- Engineer investigations begin with a defensible question and cite project-specific evidence; they do not manufacture a cross-project philosophy merely to fill a taxonomy.
- Visitor preferences live in the visitor's browser; the first release does not require an Observatory backend.
- A deployment URL, a successful platform deployment, an embeddable frame, and a healthy application are four different claims.

The book is intentionally a development-stage record. Mystify itself is not yet a completed project story in the same sense as the mature project books. It is being documented now because its implementation has reached a point where the history can support future investigations, not because release readiness has been established.

## Related project issues

- [#144 — Release roadmap](https://github.com/Mystify7777/Mystify/issues/144)
- [#148 — Recruiter presentation and project stories](https://github.com/Mystify7777/Mystify/issues/148)
- [#174 — Mode-aware project presentation](https://github.com/Mystify7777/Mystify/issues/174)
- [#179 — Cross-project engineering philosophies](https://github.com/Mystify7777/Mystify/issues/179)
- [#200 — Explorer story coverage](https://github.com/Mystify7777/Mystify/issues/200)
- [#201 — Engineer investigation coverage](https://github.com/Mystify7777/Mystify/issues/201)
- [#202 — Explorer and Engineer depth paths](https://github.com/Mystify7777/Mystify/issues/202)
- [#203 — Genuine project screenshots](https://github.com/Mystify7777/Mystify/issues/203)
- [#123 — Observatory Index completion](https://github.com/Mystify7777/Mystify/issues/123)
- [#125 — Spatial Index rendering](https://github.com/Mystify7777/Mystify/issues/125)
- [#126 — Node inspection and discovery state](https://github.com/Mystify7777/Mystify/issues/126)
- [#73 — Production contact delivery](https://github.com/Mystify7777/Mystify/issues/73)
- [#94 — Integrated responsive and accessibility review](https://github.com/Mystify7777/Mystify/issues/94)
- [#19 — Production deployment and readiness](https://github.com/Mystify7777/Mystify/issues/19)

[Back to the library](../../README.md)
