# 8. What the current master does and does not prove

The Observatory has accumulated a substantial shell and project experience, but its implementation status must be read from the current repository rather than an older planning snapshot.

The current product brief is version 1.6, dated 15 December 2026. Its repository snapshot predates the reviewed master. The brief is still the source for owner decisions, but its repository-reality section is historical. This book therefore pins its implementation claims to master at `916390409c02735f0ca2f1b40b298676633ab62f`, the merge commit for PR #241 on 20 December.

## Three recent changes that refine the shell

The final stretch of the reviewed history includes three useful, distinct improvements:

### PR #239: let app content use the window

PR #239 added `useFillHeight` and adjusted the Certifications, Lab, Profile, and Projects app layouts. The hook measures available desktop window height, accounts for padding and the header row, and observes size changes. It leaves the existing content-sized mobile sheet behavior alone.

The PR record reports focused DOM coverage for initial measurement, resize, minimum height, hidden-window behavior, and the non-desktop fallback. It also records a passing type-check and build, and a clean Prettier pass for the affected area. Those are historical PR-reported checks, not checks rerun for this book.

### PR #240: a project can have more than one module map

PR #240 extended the Engine Room module-map model. A project may have multiple maps, each with an optional tab; the first map remains the overview for existing callers. The DevLens project gained a deeper `@devlens/panel` map with 18 modules and 18 links.

The Engine Room only shows the map switcher when a project has more than one map. Evidence links can select the map that contains the cited files before scrolling to it. The PR description records a 126-file, 1,713-test run, type-check, lint, build, and desktop/phone browser checks. Again, these are checks reported by that PR, not a fresh execution in this documentation pass.

The Mystify shell map itself was introduced earlier: its source comment pins the selected 14-file, 25-link shell slice to the PR #235 merge commit. It should not be attributed to PR #240.

### PR #241: the chrome can move out of the way

PR #241 added the optional status-bar/dock auto-hide behavior. It includes the visitor preference, eligibility rules, edge reveal controller, shell integration, window-manager coordination, and focused tests. The merged commit is the reviewed master revision for this book.

This feature is a useful example of the Observatory's visual metaphor serving the content: the shell can yield space to a window without losing a way to recover its controls.

## Release readiness is a separate question

The roadmap issue #144 records the Observatory as active development. Its 15 December deployment inventory says Mystify Observatory was active but not deployed, with Vercel Free as the initial hosting target after content, contact, and release blockers are resolved.

The current master revision proves that PR #241 is merged. It does not prove that the Observatory has since been deployed or that its public production journey has been tested.

Several work areas remain distinct:

| Area | Current issue status / boundary |
|---|---|
| Recruiter dashboard summaries and contribution lines | #148 remains open |
| Portfolio-wide Engineer investigation coverage audit | #201 remains open |
| Explorer story coverage | #200 remains open |
| Project-to-investigation/story depth paths | #202 remains open |
| Genuine project screenshots | #203 remains open |
| Responsive media loading and presentation | #180 remains open |
| Integrated desktop/tablet/mobile and accessibility review | #94 remains open |
| Production contact delivery | #73 remains open |
| Production deployment and release verification | #19 remains open |
| Spatial Explorer Index | #125 and #126 remain open |

Issue #58's shared Projects integration is closed. Issue #71's practical Explorer catalogue is closed. Issue #72's Engine Room integration and first evidence-backed inspection is closed. Issue #179's initial cross-project philosophy structure is closed. These closures should not be used to imply that every related presentation, coverage, or release issue is complete.

## The distinction between implementation and verification

A merged PR is evidence that a code change entered master. It is not automatically evidence that:

- a deployed service is healthy;
- a public URL is still reachable;
- an iframe is allowed by the destination;
- a contact message reaches a real recipient;
- a complete accessibility review has passed;
- every viewport behaves correctly;
- a test suite still passes under every supported Node version.

The current product brief and issue #144 make these distinctions explicit. The stories should preserve them. It is better to write “the repository contains this implementation” than to claim “the product works in production” when no production test establishes that.

## Evidence and limits

- [Current master commit](https://github.com/Mystify7777/Mystify/commit/916390409c02735f0ca2f1b40b298676633ab62f)
- [PR #239](https://github.com/Mystify7777/Mystify/pull/239)
- [PR #240](https://github.com/Mystify7777/Mystify/pull/240)
- [PR #241](https://github.com/Mystify7777/Mystify/pull/241)
- [Issue #144 — release roadmap](https://github.com/Mystify7777/Mystify/issues/144)
- [Issue #19 — production readiness](https://github.com/Mystify7777/Mystify/issues/19)

The repository and issue state may move after this review. Refresh the pinned revision and open/closed issue table before using this chapter as a current release report.
