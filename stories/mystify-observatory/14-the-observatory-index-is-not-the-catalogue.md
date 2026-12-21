# 14. The Observatory Index is not the catalogue

The Observatory Index has a world model, an information architecture, and an approved discovery direction. That does not mean the complete spatial discovery experience exists. The distinction matters because the Index is an optional way to discover relationships in the portfolio, while the practical Explorer catalogue remains the direct route to projects.

This chapter separates the foundation already recorded in the repository from the spatial and discovery work still described by the backlog. The Mystify source reference for this book is `916390409c02735f0ca2f1b40b298676633ab62f`. The issue descriptions below were checked on 20 December 2026; they are plans and acceptance criteria, not implementation verification.

## The model came before the map

Issue [#123](https://github.com/Mystify7777/Mystify/issues/123) records that PR #138 delivered the typed world model and session contract. The world references canonical project and application records and derives only grounded connections such as project/version relationships, shared technologies, and investigations. It is not intended to become a second source of project facts.

The approved Index information architecture names five areas:

- **Observatory Index:** the spatial entry point.
- **Project Constellations:** relationships between projects and versions.
- **Evidence Archive:** paths into existing evidence.
- **Signals / Recent Traces:** visitor-local records of discoveries.
- **Explorer Terminal:** a practical command-oriented way to navigate.

The model and the information architecture establish a foundation. They do not prove that all five areas have been rendered, integrated, or accepted as a complete visitor experience.

## Spatial rendering is a separate layer

Issue [#125](https://github.com/Mystify7777/Mystify/issues/125) describes the remaining spatial presentation work: render sectors, nodes, and meaningful connections from the shared world model; show understandable states for catalogued, uncatalogued, and unavailable or restricted nodes; and let visitors inspect a node and open its canonical destination.

The constraints are as important as the visual target:

- Do not hard-code a second copy of project data.
- Do not invent connections or fictional sector lore to fill empty space.
- Do not introduce a general-purpose graph engine or elaborate physics simulation.
- Do not make color the only way to distinguish node states.
- Support keyboard and touch, readable labels, and reduced motion.
- Design a deliberate touch/mobile composition rather than shrinking the desktop map.

The spatial layer should make real relationships easier to see. It should not manufacture a universe around missing data.

## Discovery is a record of what was opened

Issue [#126](https://github.com/Mystify7777/Mystify/issues/126) defines node inspection and visitor-local discovery history. Opening an approved discovery records a stable discovery ID in browser local storage. The visitor can inspect the canonical content, see opened discoveries through Signals / Recent Traces, and clear the history with understandable confirmation or feedback.

The first approved path is AquaVeda v0 → v1 → v2. HaloTask evolution is conditional on chronology being verified against repository history and Stories material. The issue explicitly rejects dwell thresholds, repeated-visit requirements, rewards, streaks, gated access, accounts, analytics, leaderboards, and backend persistence.

This is a useful boundary: discovery reveals existing information; it does not turn portfolio browsing into a game or make important content harder to reach.

## The catalogue remains the dependable path

A visitor should never need to understand the spatial metaphor to find a project. The Explorer catalogue remains available as the direct, complete route. Discovery is an optional layer over canonical project and story records, not a replacement for ordinary navigation.

This also affects failure behavior. Unknown or removed discovery IDs should not break the Index. A missing node relationship should not be filled with an invented edge. If an area is unavailable or incomplete, the practical route to the project must remain usable.

## What can be claimed today

The issue history supports the existence of a typed world-model foundation and an approved design for the Index. The open work in #123, #125, and #126 describes the spatial renderer, inspection flow, and discovery state as remaining work at the time those issues were checked.

Do not describe the complete five-area Index as implemented solely because its names appear in a product proposal or a registry. Before writing a later implementation chapter, inspect the current source at a pinned revision and verify each area independently: what renders, what is interactive, how navigation works, what state persists, and what remains absent.

The Index succeeds when it exposes real portfolio relationships and helps visitors reach existing evidence. It does not need to become a simulation to justify its existence.
