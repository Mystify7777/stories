# 9. Investigation coverage and the next useful questions

The Observatory now has an investigation structure and a set of cross-project examples. That is not the same as complete portfolio coverage. Issue #201 remains open specifically because the initial theme implementation did not include a complete audit of which projects are covered, eligible for more depth, or missing enough evidence.

This chapter records a first-pass coverage view from the current Engineer theme source, project stories, and related issue decisions. It is intended to help plan the next investigations, not to close #201 by assertion.

## Current cross-project coverage

The current Engine Room theme source contains four questions:

| Theme | Projects represented in current examples | What the comparison actually explains |
|---|---|---|
| Repeated and stale work | HaloTask Pro, ShopStock, AquaVeda v2 | Retry identity, transactional event identity, and conditional credential generation are different answers to duplicate or stale operations |
| Untrusted input | CyberShield, DevLens | A server-side outbound URL request and an imported event batch have different side effects and therefore different validation boundaries |
| Observing without owning | CyberShield, DevLens | A read-only scan-status request is separated from a background worker; event dispatch is separated from event retention and presentation |
| Honest waiting | AquaVeda v2, HaloTask Pro, CyberShield, StockSphere | Different cold-start strategies expose different states and limits; the sources do not establish one universally best solution |

A project name appearing in a theme is not enough. The example must explain the specific implementation and cite the relevant project revision or story.

## First-pass project coverage audit

| Portfolio project | Existing depth found | Current assessment |
|---|---|---|
| AquaVeda v2 | Engineer restoration-race investigation; examples in repeated/stale work, untrusted input, and honest waiting; full Stories book | Strong source base. Preserve the v0/v1/v2 lineage, but do not create duplicate version investigations without a distinct technical question |
| HaloTask Pro | Offline queue investigation; examples in repeated/stale work and honest waiting; extensive Stories book | Strong source base for offline mutation, account isolation, completion history, and recovery investigations |
| CyberShield | TrustScan and service-boundary Stories; examples in untrusted input, observing without owning, and honest waiting | Strong candidate for a deeper project-specific investigation; source claims should remain pinned and the process-local worker must not be described as a distributed queue |
| DevLens | Stories book; examples in untrusted input and observing without owning; workspace and panel module maps | Strong candidate for an investigation about capture, dispatch, retention, session import, or plugin boundaries |
| ShopStock | Stories book; example in repeated/stale work | Useful evidence exists, but project-depth navigation and Explorer story coverage should be audited separately |
| StockSphere | Example in honest waiting; current project source and case-study content | Limited current Engineer theme coverage; further work should start from an independently verified technical question, not a forced theme |
| Mystify Observatory | Shell module map; source and PR history for project composition, window lifecycle, visitor state, and adaptive chrome | No Mystify-specific example appears in the current cross-project theme data. Several potential investigation topics are listed below, but none should be presented as an existing Engine Room investigation |
| AquaVeda v0 / v1 | Historical versions in the explicit AquaVeda evolution chain | Preserve as archive/evolution context. Do not duplicate the v2 book or imply v2 screenshots/code describe older versions |
| Sweety, Good Finds, Word Wizards, and other smaller/active entries | No qualifying Engineer investigation identified in the current theme data reviewed here | Absence is intentional until source evidence supports a useful technical question |

This is a first-pass view of the current theme source and available Stories books, not a full audit of every repository and every historical PR. Projects without a row in the current theme list are not automatically ineligible; they simply have no substantiated example in that list at this review boundary.

## Investigation candidates for Mystify itself

Mystify can support technical investigations about its own implementation. These are research candidates, not existing Engine Room entries:

### 1. One set of project facts, three presentations

**Question:** How can one project be presented differently without creating three competing sources of truth?

Potential evidence:
- Shared Projects navigation and view model.
- Recruiter case-study composition.
- Explorer project composition.
- Engineer investigation links.
- Mode-specific depth rules.

The useful comparison is not merely that the components differ. It is how the same project identity and facts survive a change in composition.

### 2. A window that survives leaving its mode

**Question:** What should happen to an application when the visitor switches to a perspective where it is not available?

Potential evidence:
- The app contract and window budget.
- Zustand window state.
- Window manager visibility.
- PR #121's preserve-mounted-window behavior.

The investigation should distinguish preserved React state and geometry from persisted browser state. Those are different mechanisms.

### 3. The visitor owns the Observatory state

**Question:** What should a portfolio remember, and what must an explicit reset actually forget?

Potential evidence:
- `VISITOR_STORAGE_KEYS`.
- `resetObservatory()` and `resetVisitorMemory()`.
- `docs/visitor-state.md`.
- The separate context-menu `hardReset` path documented as a remaining inconsistency.

This could become a useful investigation in state ownership and reset semantics, provided the known mismatch is either corrected or kept visible.

### 4. A shell that makes room without losing its controls

**Question:** How can the shell yield viewport space to a window while preserving a reliable way to recover navigation?

Potential evidence:
- PR #239's fill-height measurement.
- PR #241's auto-hide eligibility, reveal controller, and window coordination.
- Reduced-motion and pointer-capability branches.
- Responsive acceptance still tracked by #94 and #180.

This is a narrow interaction story, not evidence of a general-purpose windowing platform.

## Cross-project themes that may grow later

The current set already suggests several defensible themes, but they should be expanded only when a new example adds a real contrast:

- **State and identity:** HaloTask's account-bound queued work, AquaVeda's restoration generation, and Mystify's visitor-owned shell state are not the same state problem. A comparison must explain what each state represents and who owns it.
- **Trust and boundaries:** CyberShield's outbound URL validation and DevLens's import validation can be compared with Mystify's distinction between canonical project facts and presentation content, but only if the investigation focuses on what each boundary protects.
- **Observability and separation of concerns:** DevLens and CyberShield have runtime/process examples. Mystify's module map is a static architecture map, not runtime observability. It must not be presented as a live system monitor.
- **Resilience and graceful degradation:** HaloTask offline work, cold-start handling across several projects, and Mystify's responsive fallbacks may be related, but a shared theme needs a concrete failure and recovery path in each example.

## Work still needed for the audit

To complete #201, the coverage review should:

1. Compare every current registry project ID against existing investigation records and current theme examples.
2. Inspect each candidate project's current source and relevant Stories chapter, not only its README.
3. Identify the best evidence-backed question for each eligible project.
4. Record projects with insufficient material without creating placeholder investigations.
5. Link project detail to an investigation only when the destination exists.
6. Keep implementation facts, authored decisions, historical recollections, observed results, and explanatory models distinguishable.
7. Preserve project context when moving between Projects and Engine Room.

Issue #202 separately coordinates project-detail links to Explorer stories and Engineer investigations. Issue #200 owns Explorer story coverage. A coverage table in this book is supporting documentation, not proof that either navigation path is already implemented.

## Evidence and limits

- [Issue #201 — Engineer coverage audit](https://github.com/Mystify7777/Mystify/issues/201)
- [Issue #202 — project depth paths](https://github.com/Mystify7777/Mystify/issues/202)
- [Issue #200 — Explorer story coverage](https://github.com/Mystify7777/Mystify/issues/200)
- [Issue #179 — philosophy-led investigation structure](https://github.com/Mystify7777/Mystify/issues/179)
- [Current theme source](https://github.com/Mystify7777/Mystify/blob/master/src/features/engineer/engine-room/themes/content.ts)
- [Current Mystify shell module map](https://github.com/Mystify7777/Mystify/blob/master/src/features/engineer/engine-room/module-map/content/mystify-shell.ts)

The coverage view is intentionally provisional. The next source review should update it against the current registry and the actual Stories content before issue #201 is closed.
