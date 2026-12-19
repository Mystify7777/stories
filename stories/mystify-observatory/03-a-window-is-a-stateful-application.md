# 3. A window is a stateful application

The desktop metaphor is useful only if it gives the visitor a predictable way to open, focus, move, resize, minimize, and revisit applications. If every feature implements those behaviors independently, the Observatory becomes a set of unrelated pages wearing the same wallpaper.

The shell is therefore an application host. It owns the shared lifecycle; registered applications supply their own content.

## The shell's main responsibilities

The current implementation separates several concerns:

- **App contract and registry:** stable app IDs, metadata, launch intents, mode availability, and launch planning.
- **Zustand Observatory store:** active mode, windows, focus/stacking, and notifications.
- **Window manager:** frame presentation, visibility, desktop positioning, sizing, and mobile sheet behavior.
- **Window budget:** per-mode window limits and decisions about what happens when modes change.
- **Dock:** application launchers, notification indicators, and mode-specific ordering.
- **Notification model and surface:** notice lifetime, badge counts, and visible toasts.
- **Shell:** coordinates the gateway, mode, commands, app launch, and the shared surfaces.

The module map added to the Engine Room makes this boundary inspectable. It contains a hand-picked 14-file window-core slice with 25 import links. It is not a map of the entire repository. The map intentionally leaves out other shell areas such as the command palette, status bar, side panels, and context menu.

One useful architectural detail is the dependency direction: the store is used by the shell/window components, but the map does not show the store importing the shell. The shared state layer is not supposed to depend on the presentation host that consumes it.

## Windows have a lifecycle, not just a rectangle

A window is more than its position and dimensions. It has an application identity, open/minimized/suspended state, focus order, and mode eligibility.

The window manager supports floating, movable windows on desktop and a single sheet-like presentation on small screens. Geometry is kept in a separate pure module that handles default placement, movement, resizing, clamping, and edge snapping.

The window budget applies mode-specific limits. That keeps the desktop from becoming an unbounded pile of windows and lets each perspective retain its intended interaction density.

## The important mode-switch decision: hide, do not destroy

PR #121 established a product invariant: mode-restricted windows remain mounted but hidden when a visitor changes perspective. Their local React state and geometry survive and become available again when the visitor switches back.

This matters because mode switching is not supposed to behave like closing every application. A visitor may open a technical inspection in Engineer, switch to Recruiter to review a project summary, then return to Engineer. The mode transition should not silently erase the inspection state.

That invariant is a stronger statement than “remember the selected project.” It preserves the state of the application surface itself.

## The dock is a launcher and a small state surface

The dock is not simply a row of icons. It is the launch path into registered applications, reflects notification state, and supports ordering where the mode allows it.

The implementation history records different policies by mode: Recruiter order is fixed, Explorer order is session-scoped, and Engineer order is persisted. The dock arc and pointer reordering are separate concerns. The reordering interaction uses pointer behavior for mouse and touch, while React receives the final order rather than every intermediate pointer movement.

That separation keeps the visual arc from becoming entangled with the stored order.

## The shell is not the project database

The shell coordinates application opening and navigation intents. It should not contain project summaries, duplicate project records, or own the business logic of individual apps. Project content stays in the shared project layer; the shell supplies the host environment.

This boundary also prevents a giant conditional from becoming the only way to add a new application. The app registry and contract provide a stable place to describe applications and how the shell can open them.

## Evidence and limits

- [PR #121 — preserve mode-restricted windows](https://github.com/Mystify7777/Mystify/pull/121)
- [PR #235 — cited-file map navigation](https://github.com/Mystify7777/Mystify/pull/235)
- [PR #240 — multi-map support and DevLens panel drill-down](https://github.com/Mystify7777/Mystify/pull/240)
- [Current Mystify shell module map](https://github.com/Mystify7777/Mystify/blob/master/src/features/engineer/engine-room/module-map/content/mystify-shell.ts)
- [App contract](https://github.com/Mystify7777/Mystify/blob/master/src/components/shell/apps/contract.ts)
- [Window manager](https://github.com/Mystify7777/Mystify/blob/master/src/components/shell/window-manager.tsx)
- [Window geometry](https://github.com/Mystify7777/Mystify/blob/master/src/components/shell/window-geometry.ts)

The map is a selected slice, not a complete architecture inventory. It documents static import relationships at the pinned revision and does not prove runtime behavior, performance, or every possible interaction. The current map's source comment pins its inspected files to the PR #235 merge revision `baf8030c2783d234d51378b77ccbbce22933f6e1`.
