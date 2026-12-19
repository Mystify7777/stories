# 15. Deferred by design

A backlog records work that has not been completed. It does not explain whether that work is blocked, unwanted, unnecessary for the first release, or deliberately postponed. Mystify has several capabilities in the last category. Keeping that distinction visible prevents future implementation work from treating every idea in an old wireframe as an unconditional requirement.

This chapter records the product boundaries in the current brief and related issue history. The book's source reference is Mystify at `916390409c02735f0ca2f1b40b298676633ab62f`; the brief is a product-direction document, not proof that each decision has been implemented.

## The portfolio comes first

The current product brief states the governing priority plainly: Mystify is a portfolio first, not an ontology engine that happens to have a website attached to it. The visitor should be able to evaluate, explore, and inspect real engineering work. Visual quality and interaction matter, but they must not obscure the content or delay the useful journeys.

The release roadmap [#144](https://github.com/Mystify7777/Mystify/issues/144) reinforces the sequence: stabilize core journeys and complete evidence before optional simulation or decorative systems. That makes some apparently exciting features lower priority by design.

## The Entity Runtime is not permission to activate the characters

PR #139 introduced a shared Entity Runtime foundation. The Observatory Index issue #123 explicitly says Knight/Fairy behavior is deferred from the first release and must remain dormant. The existence of runtime infrastructure is not evidence that the character experience is active, complete, or required for the Index.

The deferred direction includes character appearances, cursor intervention or misdirection, entity-driven content, and related ambient interactions. These ideas may eventually add atmosphere, but they are not prerequisites for finding projects, understanding contributions, opening evidence, or contacting the owner.

Future work should not activate them merely because a reusable runtime exists. It needs a separate product decision and a clear explanation of how the behavior improves the visitor experience without interfering with accessibility, reduced motion, or the portfolio's primary tasks.

## Full wireframe depth is not a release contract

The locked wireframes are a strong visual and interaction reference. The current brief explicitly treats them as a guide rather than a pixel-perfect implementation contract. The approved approach is to release simplified, useful interfaces first, then revisit deeper interaction only when the value is clear.

The same principle applies to mobile. The first-release direction is straightforward mobile navigation, not a desktop operating-system metaphor squeezed into a narrow viewport. A richer Android-like interaction model is a possible later refinement, not a requirement to make the first release useful.

Likewise, the first release needs the dark Observatory theme and semantic design tokens, not a full theme system. Additional themes can be considered later without pretending that theme extensibility is itself a visitor-facing feature.

## No backend just because the name says Observatory

The brief rejects introducing a backend merely because the product is called an Observatory. Static typed content and browser-owned preferences are sufficient for the initial portfolio. Optional discovery history can live in local storage. Backend-dependent features should be reconsidered after release only when their concrete requirements are understood.

That boundary prevents speculative infrastructure from becoming a substitute for finishing the actual site. There is no first-release requirement for accounts, analytics, leaderboards, cloud-synced discovery, or a general-purpose telemetry service.

## Deferred does not mean forgotten

A deferred feature should have a reason, a boundary, and a condition for reconsideration. For Mystify, the recurring reasons are straightforward:

- It does not improve the core portfolio journey enough to justify delaying release.
- It adds complexity before the underlying content or evidence is ready.
- It risks inventing behavior or relationships that the source does not establish.
- It belongs to a later refinement after real visitor needs can be observed.

This is different from an unresolved release blocker. Contact delivery, genuine project evidence, integrated responsive review, and production smoke testing are not optional atmosphere. They are part of making the portfolio usable and truthful. The Index's spatial layer is an approved optional experience with unfinished implementation. Character behavior is explicitly deferred. These statuses should not be blended together.

## Reconsideration should be evidence-led

A future proposal to activate a deferred feature should state the visitor problem it solves, the smallest useful scope, the source-backed content it depends on, and the accessibility/performance cost. It should also say what it will not do. If the feature has no clear benefit beyond making the Observatory feel more like a game, it can remain deferred.

The discipline is not anti-ambition. It keeps ambition from consuming the work that makes the portfolio valuable in the first place.
