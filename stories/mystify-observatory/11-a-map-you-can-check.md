# 11. A map you can check

A module map is useful only if a reader can tell what it represents, where its edges came from, and what it deliberately leaves out. Otherwise it is architecture artwork: attractive, vaguely plausible, and impossible to audit.

Mystify's Engine Room maps take a narrower approach. They describe selected source files and import relationships at a pinned repository revision. The map is a static, inspectable slice of source structure. It is not runtime telemetry, a dependency scanner for every language construct, or a claim that every architectural relationship can be reduced to an import edge.

## The extractor's most important feature is refusal

The generator lives at `scripts/module-imports.mjs`. It reads JavaScript and TypeScript source files and prints a JSON graph containing file nodes and import edges.

It handles relative imports and configured path aliases, common import and re-export forms, extensionless TypeScript paths, and follows named re-exports to the file that defines the imported name. When a path crosses a re-export facade, the edge can retain a `via` trail so the reader can see that indirection rather than treating it as a direct import.

The script deliberately omits type-only imports because those are erased at runtime. It also omits package imports and files outside the selected folder. Tests and barrel files are skipped in folder mode to avoid turning a barrel into a misleading hub connected to everything.

Most importantly, the script does not silently guess when it encounters a relative dependency it cannot resolve or a dynamic `import()`/ `require()` it cannot statically follow. Those cases are reported as unsupported and the process exits unsuccessfully instead of printing a graph that looks complete while missing edges. A dependency that escapes the selected folder is also an error in reachability mode.

That refusal is a design decision. A partial graph can still be useful, but only when its limits are visible. A silently incomplete graph is worse because it invites the reader to trust an absence that the tool never established.

## A map has a declared scope

The generator supports three useful ways to define a map:

- **Folder mode** reads source files in a folder, with optional barrel exclusions.
- **Reachability mode** starts from named files and follows their dependencies recursively. A dependency outside the chosen folder is an error rather than a silently omitted edge.
- **Explicit-only mode** uses exactly the named files and includes only links between those files. It is appropriate when the question is intentionally about a hand-picked subsystem, but the map must say that it is a selected slice.

The Mystify shell map uses explicit-only mode. Its content file documents the command and names the 14 selected files that form the shell's window core. The 25 edges are links between those selected files only. Command palette, status bar, side panels, context menu, and other shell files are intentionally outside this map.

This scope is not a weakness to hide. It is the reason the map can answer a focused question without pretending to represent the whole shell.

## Revision pins make links reproducible

Each map stores a full 40-character source revision. When a reader selects a module, the generated GitHub URL points to that exact revision rather than to a moving branch. A module's source link therefore remains meaningful after the repository changes.

The map registry supports more than one map for a project. DevLens, for example, has a workspace overview and a separate `@devlens/panel` package map. The panel map records 18 modules and 18 links, with its own pinned DevLens revision. The Mystify shell map is one map in the same registry, not a special diagram with a separate data model.

The module-map tests check that revisions are full SHAs, that generated URLs use the map's revision and folder, and that node and edge references are internally consistent. These checks validate the map data and link construction; they do not prove that the extractor models every possible JavaScript or TypeScript loading behavior.

## A map should disclose its slice

The source model makes the scope and revision first-class fields. The map's caption can tell the reader what is being shown, and the module descriptions explain what each selected file does. Links represent import relationships, not every form of conceptual collaboration, runtime messaging, shared data, or control flow.

That distinction prevents a common misreading: no edge does not necessarily mean no relationship. It means no qualifying import edge was recorded inside the declared map slice under the extractor's rules.

The user interface adds a second layer of inspectability. A reader can focus or point at a module to see its description and the modules it uses or that use it. Selecting a module asks for confirmation before opening the source file. The destination is pinned to the map's revision. On small screens, the map is represented as a list with the same descriptions and confirmation behavior rather than forcing a dense graph into a narrow viewport.

The UI tests cover node and link counts, descriptions, hover and keyboard focus, related-edge highlighting, confirmation and cancellation, revision-pinned navigation, and the small-screen list. These are targeted behavior checks, not a substitute for a broader accessibility or cross-device audit.

## The audit asks whether investigations can reach a map

A map's value in the Engine Room is not measured by how many nodes it contains. The practical question is whether an investigation step can point a reader to source structure that helps them verify the claim.

The project audit recorded **15 of 17 reviewed steps landing on a module map**. That is a useful coverage signal, not a universal quality score. It says that most of the reviewed steps had a map destination; it does not say that the map alone proves the step, that every link is the best possible evidence, or that the remaining two steps are necessarily defects. A step may need a specific source file, a test, a PR, or an explanation rather than a graph.

For that reason, the step-to-map count should be treated as an audit result tied to the exact investigation set and Mystify revision used for the audit. It must be recalculated when either changes. The count is not a permanent property of the Observatory.

## What this engineering contribution actually demonstrates

The map system demonstrates a practical way to make selected architecture navigable without hiding its assumptions:

1. Extract relationships from source using a tool that fails visibly when it cannot safely follow a dependency.
2. Make the selection strategy explicit rather than imply that every map is exhaustive.
3. Pin the map to a source revision and use that revision for outbound links.
4. Keep node descriptions and edge semantics narrow enough to be checked.
5. Test the data model, layout invariants, keyboard and pointer interactions, confirmation, and responsive fallback.
6. Audit whether investigation steps have useful map destinations, while preserving other evidence types where a map is not the right proof.

This is a substantial engineering contribution because it turns a diagram into a traceable reading interface. The claim is not that the map knows the whole system. The claim is that it tells the reader what it knows, how it knows it, and where its boundary lies.

## Evidence and limits

- [Extractor](https://github.com/Mystify7777/Mystify/blob/916390409c02735f0ca2f1b40b298676633ab62f/scripts/module-imports.mjs)
- [Map types](https://github.com/Mystify7777/Mystify/blob/916390409c02735f0ca2f1b40b298676633ab62f/src/features/engineer/engine-room/module-map/types.ts)
- [Map registry and pinned URL construction](https://github.com/Mystify7777/Mystify/blob/916390409c02735f0ca2f1b40b298676633ab62f/src/features/engineer/engine-room/module-map/registry.ts)
- [Mystify shell map](https://github.com/Mystify7777/Mystify/blob/916390409c02735f0ca2f1b40b298676633ab62f/src/features/engineer/engine-room/module-map/content/mystify-shell.ts)
- [Module-map tests](https://github.com/Mystify7777/Mystify/blob/916390409c02735f0ca2f1b40b298676633ab62f/src/features/engineer/engine-room/module-map/module-map.test.ts)
- [Module-map UI tests](https://github.com/Mystify7777/Mystify/blob/916390409c02735f0ca2f1b40b298676633ab62f/src/features/engineer/engine-room/module-map/module-map-view.dom.test.tsx)

The 15-of-17 figure is recorded as an audit result, not independently recomputed in this documentation change because the exact audited investigation-step inventory was not available in the reviewed source set. The source revision used for the code references is `916390409c02735f0ca2f1b40b298676633ab62f`; the Mystify shell map itself is pinned to `baf8030c2783d234d51378b77ccbbce22933f6e1`. The module-map UI tests were inspected as source, not executed during this writing pass.
