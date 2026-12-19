# 2. One project, three readings

The shared Projects experience solves a subtle consistency problem. If Recruiter, Explorer, and Engineer each own a separate project page, the same project can slowly acquire different facts, links, statuses, and histories. The user may see three presentations, but the underlying project must remain one thing.

The project's presentation can vary. Its truth cannot.

## The shared content contract

The current product direction keeps project facts in a canonical source and lets each mode apply its own depth and composition. A mode-specific view model may choose what to show first or what to leave for deeper inspection. It must not rewrite the project record.

The Projects application therefore acts as a shared destination rather than three independently maintained project catalogues. The shell coordinates opening and navigation; it does not become another project renderer.

The core navigation contract uses stable project IDs:

- Open the shared project index.
- Select a project and open its detail presentation.
- Return to the index without losing the selected context.
- Handle a missing or invalid project ID predictably.
- Preserve explicit version links, especially AquaVeda v0 → v1 → v2.
- Keep project facts and status identical when the visitor changes mode.

Issue #58 made this contract explicit. It required all three modes to reach the same registry-backed project data and renderer, with Recruiter depth bounded, Explorer oriented around discovery, and Engineer exposing deeper evidence without duplicating Engine Room behavior. It also required mode changes to preserve the selected project.

## Shared behavior, different compositions

The later presentation work under #174 separated the project experience into focused pieces:

| Work | Result recorded in the repository |
|---|---|
| #175 / PR #185 | Audited the existing project presentation and defined the mode-aware presentation contract |
| #176 / PR #195 | Unified project detail and project actions; detail-first navigation |
| #177 / PR #199 | Added the Recruiter project composition and case-study detail |
| #178 / PR #204 | Added a story-led Explorer composition |
| #179 / PR #205 | Added question-led, cross-project Engineer themes and examples |
| #180 | Responsive media/loading refinement remains open |

The same project can consequently be introduced in plain language, explored through its context and evolution, and inspected through its engineering evidence. These are complementary readings, not duplicate content systems.

## Detail first, then action

The owner decision in #174 prefers a project detail presentation as the first step. From there, the visitor can inspect the project, launch it when a verified destination exists, open its repository, follow an external destination, or move into relevant Engineer material.

The launch path is deliberately conditional:

1. A recorded URL is not automatically a verified deployment.
2. A verified deployment is not automatically embeddable.
3. A frame that loads does not prove the application is healthy.
4. If framing is blocked or uncertain, the project detail and new-tab fallback must remain useful.

The current direction prefers embedded project windows where the existing framing-header check permits, with a new-tab fallback. The distinction between `VERIFIED_LIVE` and `URL_RECORDED` is intentional. An embed is a presentation capability, not a deployment verification system.

## Why not a graph database?

The early project architecture explored formal relationships. The practical implementation uses explicit project IDs, version relationships, recorded technologies, and authored investigation links. This is sufficient for the current portfolio.

A graph becomes justified only if the actual visitor experience needs graph traversal that direct relationships cannot provide. A relationship map is approved when its edges are grounded in explicit project/version relationships or verified engineering connections. Similar-looking projects do not automatically have a meaningful relationship.

## Mode switching is not a data migration

A mode switch should not replace the selected project, change its facts, or create a second project state. It changes the lens.

The project integration and navigation work in #58 was closed after the coordinated PRs #195, #199, #204, #205, and #210. The current roadmap still distinguishes this completed shared integration from remaining responsive and accessibility acceptance in #56, #94, and #180.

## Evidence and limits

- [Issue #58 — shared project integration and navigation](https://github.com/Mystify7777/Mystify/issues/58)
- [Issue #174 — mode-aware presentation plan](https://github.com/Mystify7777/Mystify/issues/174)
- [PR #195 — shared detail and actions](https://github.com/Mystify7777/Mystify/pull/195)
- [PR #199 — Recruiter composition](https://github.com/Mystify7777/Mystify/pull/199)
- [PR #204 — Explorer composition](https://github.com/Mystify7777/Mystify/pull/204)
- [PR #205 — Engineer question-led themes](https://github.com/Mystify7777/Mystify/pull/205)
- [PR #210 — Engine Room question handling/navigation persistence](https://github.com/Mystify7777/Mystify/pull/210)

The existence of the shared contract does not prove that every project has complete content, screenshots, a verified public destination, or a relevant investigation. Those gaps are tracked separately rather than filled with generic placeholder links.
