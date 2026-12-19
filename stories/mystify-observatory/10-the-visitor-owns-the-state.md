# 10. The visitor owns the state

A portfolio can remember a visitor without creating an account system. Mystify's shell has a small amount of continuity to preserve across visits: the selected perspective, motion preference, dismissed onboarding, and a few interface choices. The engineering question is not how much can be persisted. It is how to make ownership explicit, keep the list auditable, and make a reset mean what its confirmation says.

This chapter describes the implementation documented at the Mystify revision pinned in the book README. The visitor-state document itself records an audit at `f5f4d1b`; that is a separate source boundary and should not be mistaken for the book's overall repository revision.

## Browser state, not an Observatory account

The current design has no backend for shell preferences. Visitor-owned state stays in the browser, split between local storage for choices intended to survive a browser restart and session storage for tab-scoped choices or bookkeeping.

The registry in `src/components/shell/visitor-data.ts` is the canonical list of local and session keys. It includes:

- The last selected perspective and reduced-motion preference.
- Recruiter Quick Access dismissal and the optional auto-hide preference.
- Dock ordering and recent command identifiers/timestamps.
- Intro-seen flags and the visit count.
- A session-scoped background choice and a marker preventing the current tab from counting the same visit twice.

This is intentionally a short list. Project records, authored portfolio content, app configuration, and hosted-project accounts are not visitor preferences and do not belong in this reset boundary.

## A key registry is an ownership contract

A storage key without an owner becomes an orphan: one component writes it, another clears it, and nobody can explain whether it is a preference, application configuration, or stale data. Mystify makes the key registry explicit. Each entry identifies its storage area, owner, and the fact it remembers in visitor-facing language.

The registry also provides the basis for the reset confirmation. The list shown to the visitor and the list actually cleared are generated from the same source, reducing the chance that the interface promises to forget something the implementation leaves behind.

A source-scanning test looks for Observatory-style key names and requires them to be accounted for in the visitor registry or the explicit keep list. This is a useful guard against silently adding persistent state outside the ownership model. It does not prove that every state transition is correct, nor does the presence of a test file prove that it was run during this documentation pass.

## Persistence is only half the state

Some visitor choices have in-memory copies. Clearing browser storage alone does not erase values already held by a Zustand store or module-level memory. The visitor-state documentation calls out dock ordering, recent commands, and background choices as examples.

The reset therefore has two responsibilities:

1. Reset the in-memory stores and module-owned copies.
2. Clear the explicitly registered browser keys.

The ordering matters. If storage is cleared first, a still-running component may react to a state change and write an old value back. The documented implementation resets memory first and removes the registered keys afterward. A full navigation then starts the application from the cleared state.

This is why a storage-prefix sweep is not an adequate substitute. It cannot see in-memory state, and it may delete unrelated keys that merely happen to share a prefix.

## Reset is a product promise

“Reset Observatory” is a visitor-triggered command with confirmation. It is not a side effect of changing modes, navigating, or reloading. Its scope is limited to the visitor-owned keys and memory described by the registry.

The reset deliberately leaves application configuration, project data, static assets, unrelated origin storage, other sites, and hosted application accounts alone. Index and Explorer discovery progress are not persisted at the documented boundary, so there is currently nothing to clear for them. If that changes, the new key must be added to the ownership registry.

The confirmation gives Cancel initial focus. The visitor must make an explicit choice before the reset proceeds. This is a small interaction detail, but it belongs to the same contract: destructive actions should not happen because focus happened to land on the wrong button.

## The known split-brain reset

The documentation identifies a second reset path in the desktop context menu, `hardReset`. It confirms and reloads, but removes keys by prefix and does not reset the in-memory copies. It is therefore not equivalent to `resetObservatory()`.

This is not a theoretical distinction. A prefix-based path can remove a future non-visitor key, while leaving an in-memory value alive until reload. The recommended follow-up is to route the context menu through the same `resetObservatory()` implementation and remove the duplicate path. Until that change is verified in source, investigations should describe the inconsistency rather than imply that reset behavior is unified.

## What this design does and does not establish

The source and visitor-state document establish a browser-owned state model, a declared key registry, explicit in-memory reset responsibilities, and a deliberate reset sequence. They do not establish that every browser storage failure is recoverable in all environments, that future state additions will automatically be correct, or that the separate context-menu path has been unified.

The distinction is important for a portfolio. Persisting a few preferences is not a reason to introduce an account service, database, or synchronization layer. The current scope is intentionally local and small.

## Evidence and limits

- [Visitor-state documentation](https://github.com/Mystify7777/Mystify/blob/916390409c02735f0ca2f1b40b298676633ab62f/docs/visitor-state.md)
- [Visitor key registry](https://github.com/Mystify7777/Mystify/blob/916390409c02735f0ca2f1b40b298676633ab62f/src/components/shell/visitor-data.ts)
- [Reset implementation](https://github.com/Mystify7777/Mystify/blob/916390409c02735f0ca2f1b40b298676633ab62f/src/components/shell/reset-observatory.ts)
- [Visitor state coverage test](https://github.com/Mystify7777/Mystify/blob/916390409c02735f0ca2f1b40b298676633ab62f/src/components/shell/visitor-data.test.ts)

The visitor-state document records its own audit at `f5f4d1b`. The separate `hardReset` path is documented as an unresolved inconsistency at that evidence boundary. This chapter does not claim a fresh browser test or a new execution of the test suite.
