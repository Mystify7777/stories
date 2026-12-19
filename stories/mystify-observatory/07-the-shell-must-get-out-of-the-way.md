# 7. The shell must get out of the way

A desktop-inspired portfolio can easily spend too much of the visitor's screen on its own controls. The shell needs to feel like an environment, but the project content still needs room to breathe. Two implementation areas show how that balance is being handled: visitor-owned state and adaptive chrome.

## The first release does not need a backend

The current product direction keeps visitor preferences in the visitor's browser. The Observatory has no backend for its own shell state. The selected perspective, motion preference, intro flags, and a few interface choices are stored locally; a background choice is session-scoped.

The implementation has a single visitor-key registry in `src/components/shell/visitor-data.ts`. The accompanying `docs/visitor-state.md` explains the key ownership and reset behavior.

The documented local state includes:

- Last selected mode.
- Reduced-motion preference.
- Dismissal of the Recruiter Quick Access panel.
- Optional auto-hide preference for the status bar and dock.
- Dock ordering, with mode-specific persistence behavior.
- Recent command IDs and timestamps.
- Global and per-mode intro-seen flags.
- Visit count.

Session-scoped state includes the chosen background and the bookkeeping that prevents the current tab's visit from being counted twice.

The point is not to remember everything. It is to define exactly what the Observatory remembers and who owns it.

## Reset is an explicit visitor action

“Reset Observatory” is designed as a visitor-triggered command with confirmation. It resets in-memory stores, clears the listed visitor-owned storage keys, then reloads the entry page. Clearing storage after resetting in-memory state prevents a reactive component from writing an old value back during the reset.

The reset intentionally does not sweep every key with a matching prefix. It does not touch application configuration, portfolio content, unrelated origin data, other sites, or the user's accounts in hosted project applications.

This is a better contract than a broad storage wipe, but the current documentation records an inconsistency: the desktop context menu has a separate `hardReset` path that deletes keys by prefix and does not reset module-memory copies. The documented recommended follow-up is to make the context menu call the same `resetObservatory()` path. The two reset mechanisms should not be described as equivalent until that is done.

## Auto-hide is an opt-in desktop affordance

PR #241 added an auto-hide preference for the status bar and dock. It is deliberately not universal:

- The visitor opts in.
- It is available where a mouse or trackpad can reveal the chrome and the viewport is wide enough.
- A maximized window can also ask for the full screen.
- Resting the pointer at the top or bottom edge reveals the hidden chrome.
- The implementation uses the same shell surfaces; it does not create a second status bar or dock.

The feature is coordinated by `chrome-visibility.ts` and `chrome-controller.tsx`. The window manager observes the available content area so window geometry can respond when the chrome leaves or returns. This avoids treating auto-hide as a decorative CSS transition disconnected from the actual workspace.

The status bar, status strip, and dock expose the zones used by the reveal controller. A spacer preserves the page's layout while the status bar is visually out of the way. The implementation includes focused tests for the visibility rule and reveal behavior.

The rule also protects recoverability: the chrome does not auto-hide on a device where the visitor cannot reveal it with a pointer. A hidden control that cannot be brought back is not a useful full-screen feature.

## Window filling and responsive height

PR #239 addressed a related problem in the Projects showcase and other app surfaces. Fixed maximum heights can leave large desktop windows with unused space or cause content to feel disconnected from the window. The change introduced a small `useFillHeight` hook and changed several app regions to flex into the available height.

The hook measures the window's content area, subtracts padding and the row above the filling content, and observes resizing. It does not try to measure the mobile sheet, where the sheet is content-sized and measuring it would chase its own height. When a window is hidden and reports zero height, it retains the last measured value.

This is a practical example of the project's responsive rule: desktop can use the richer window metaphor; small screens should use straightforward, usable layouts rather than a shrunken desktop.

## Responsive work remains a release concern

The locked wireframes include a detailed status bar, dock, panels, and window surfaces. The product brief says mobile must remain straightforward and no essential interaction may depend on hover or right-click.

Issue #94 remains open for integrated desktop/tablet/mobile review, including window sizing, dock/header overlap, focus, contrast, reduced motion, and the four mode backgrounds. Issue #180 remains open for responsive media loading and cross-mode presentation quality. The existence of a responsive implementation is not the same as a completed responsive audit.

## Evidence and limits

- [Visitor-state documentation](https://github.com/Mystify7777/Mystify/blob/master/docs/visitor-state.md)
- [Visitor-state registry](https://github.com/Mystify7777/Mystify/blob/master/src/components/shell/visitor-data.ts)
- [PR #239 — fill-height layout](https://github.com/Mystify7777/Mystify/pull/239)
- [PR #241 — auto-hiding chrome](https://github.com/Mystify7777/Mystify/pull/241)
- [Issue #94 — responsive integration](https://github.com/Mystify7777/Mystify/issues/94)
- [Issue #180 — responsive media refinement](https://github.com/Mystify7777/Mystify/issues/180)

The visitor-state document records an implementation review at `f5f4d1b`, and its content is a documentation snapshot rather than a live read of browser storage. This writing pass did not perform a fresh multi-device visual or accessibility audit.
