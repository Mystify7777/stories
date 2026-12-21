# 13. The investigations we have not written

An Engineer mode with several strong investigations can still give a misleading impression of coverage. The absence of a project-specific investigation may mean that the work has not been researched, that its evidence has not been organized, or that the project does not yet contain a distinct engineering story worth telling. Those are different states. Treating them as one would turn the investigation catalogue into a completeness contest.

This chapter describes the coverage work recorded in the Mystify backlog as of 20 December 2026. The book's implementation reference remains Mystify at `916390409c02735f0ca2f1b40b298676633ab62f`; issue status and source evidence must be refreshed before a future investigation makes current implementation claims.

## Start with the evidence, not the empty slot

Issue [#201](https://github.com/Mystify7777/Mystify/issues/201) asks for an audit across the Stories repository, project repositories, and existing Engineer content. It prioritizes projects with substantive material about architecture, constraints, trade-offs, implementation challenges, failures, or lessons. CyberShield and DevLens are named as strong candidates because they have meaningful source material.

The acceptance criteria are deliberately stricter than “add a card for every project.” A selected project needs a technically meaningful investigation or a clear contribution to a cross-project philosophy. Claims should link to stories, issues, pull requests, commits, or implementation sources. The investigation must distinguish implemented behavior from intended design, historical decisions, observed outcomes, and explanatory models.

That distinction is central to the Engine Room. An investigation is not a project summary with a diagram attached. It should answer a defensible engineering question and show how the implementation and evidence support the answer.

## Explorer stories and Engineer investigations solve different problems

Issue [#200](https://github.com/Mystify7777/Mystify/issues/200) covers Explorer narrative coverage. An Explorer story should help a visitor understand a project's origin, problem, approach, features, evolution, and current state in human-readable terms. It is not necessarily a deep technical investigation.

Issue [#202](https://github.com/Mystify7777/Mystify/issues/202) coordinates both kinds of depth path from project details. A project should expose a Further depth destination only when a relevant, authored destination exists. The visitor should be able to enter that content with project context and return without losing the originating selection.

The two layers should complement each other:

- Explorer explains what the project is, how it developed, and where it fits.
- Engineer investigates why an implementation works the way it does, what constraints shaped it, and what evidence supports the explanation.
- Recruiter keeps the concise, evidence-backed account of the candidate's work. It should not become a duplicate of either long-form surface.

## Candidate coverage is not a promise of an investigation

The current backlog gives useful starting points, but not every candidate has the same status.

**CyberShield** and **DevLens** are strong candidates for further project-specific depth because the Stories repository already contains substantial technical material. That material still needs to be mapped to distinct questions and verified against the current repositories before new claims are written.

**StockSphere** should receive additional depth after owner-authored story material is available. The backlog explicitly avoids inventing a history to fill the gap.

**AquaVeda v0 and v1** should remain part of the historical and evolution context around AquaVeda v2. They should not receive duplicate standalone investigations unless the source supports a genuinely distinct technical story.

**HaloTask Pro and AquaVeda v2** already have authored Engineer investigations according to issue #202. Their existence does not establish that every relevant project path or cross-project philosophy is complete.

## A coverage audit should preserve the negative results

A useful audit needs more than a list of projects with links. For each project/version, it should record:

1. Whether an Explorer-ready narrative exists.
2. Whether a technically meaningful Engineer investigation exists.
3. Whether the available source material is sufficient for either.
4. Which claims and implementation revisions support the content.
5. Whether the project detail exposes the appropriate path.
6. Whether navigation preserves the selected project when entering and leaving deeper content.

Projects without enough evidence should be marked as such. That is a valid audit result, not a failure to complete the catalogue. It also tells future contributors what material is missing before they start writing.

## A philosophy is a cross-project explanation, not a filing cabinet

Issue [#179](https://github.com/Mystify7777/Mystify/issues/179) establishes the philosophy-led direction for Engineer navigation. A philosophy should connect a recurring engineering idea across projects and then show the concrete project-specific decisions that express it. Merely listing project names under a theme is not an investigation.

When a project offers a distinct example, explain the implementation. When it does not, leave it out. A smaller set of grounded examples is more useful than artificial symmetry.

## What remains to be done

The backlog still calls for a portfolio-wide coverage audit, additional Explorer narratives where source supports them, project-contextual depth links, and focused checks for visibility and navigation context. These are coordinated tasks rather than four independent demands to produce more prose.

The next investigation should be chosen only after inspecting the relevant project source and history. Pin the exact project revision examined, cite the corresponding Stories material, and label source-derived claims **Verified in source** where the investigation uses that convention. If the source only supports a historical explanation or an owner-confirmed decision, label it accordingly.

The goal is not to make every project look equally deep. It is to make the available depth discoverable and the missing depth honest.
