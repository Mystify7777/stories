# From SIH proposal to deliberate rebuild

**Evidence type:** Product and architecture evolution  
**Source revision:** [106ad4e](https://github.com/Mystify7777/aquaveda-v2/commit/106ad4e452f028bc1e2f9d61f7a73210e57bec10)

## The starting point was a proposal, not a finished product

AquaVeda began as a Smart India Hackathon 2024 response to Problem Statement 1690: a digital knowledge-sharing platform for water-efficient techniques and methods to minimize water scarcity. The proposal described user-generated knowledge, verified expert contributions, community discussions, collaborative water-saving projects, AI-assisted recommendations, interactive maps, crowdsourced information, and possible real-time data.

That breadth explains the original ambition. It does not establish that all those capabilities were implemented in the SIH application or in v2. The original proposal should be read as product intent, not as a shipped-feature checklist.

## V2 changed the migration question

The v2 project deliberately rejected a file-by-file port of the original application. The older application became a reference implementation: preserve proven business logic and product intent, but re-evaluate UX, architecture, and implementation quality rather than inheriting every legacy decision.

The project notes identify concrete legacy concerns that v2 should not reproduce:

- duplicated `Issue.comments[]` alongside a normalized Comment model;
- startup import mismatches and duplicated error handling;
- incomplete validation;
- weak authentication lifecycle;
- stale documentation;
- deterministic keyword rules described as if they were sophisticated AI.

The important change was philosophical as much as technical: the question became “How should AquaVeda be built today?” rather than “How do we migrate the old code?”

## A deliberately boring architecture boundary

The settled architecture keeps a Next.js web application and a separate Express domain backend in the same repository, with MongoDB persistence. ADR-0002 records the decision not to introduce an `apps/web + apps/server` workspace merely for structural fashion.

The backend owns domain logic, authorization, persistence, geospatial queries, moderation, projects, AI orchestration, and dashboard services. The frontend owns routing, rendering, layouts, metadata, and user experience. Next.js Server Components are not required to HTTP-request the application's own API just to obtain server-side data.

The persistence model begins with five core entities:

`User`, `Issue`, `Knowledge`, `Comment`, and `Project`.

Recommendation is derived output from an Issue and a recommendation service. It has no independent persistence, ownership, or lifecycle. This keeps a computed explanation from quietly becoming a domain entity.

## Scope is a product constraint

The v2 vision became broader in its language, describing civic intelligence and the ability to help communities identify, understand, prioritize, and act on environmental challenges. The project nevertheless preserves a clear product constraint: architecture may be extensible, but the product remains water-focused.

This is a useful distinction. A schema that could represent more environmental domains is not a reason to build those domains now.

## An unresolved rule was allowed to stay unresolved

The original Issue workflow required an authorized remediation actor for transitions such as `acknowledged → in_progress` and `in_progress → resolved`. Early domain notes intentionally refused to invent a REMEDIATOR role, assignment model, or Project-membership privilege before the authority rule was settled.

That question was later resolved through ADR-0007's grant model. The current service contract obtains remediation authority from an accepted grant held by the actor, not from role, ownership, reporter status, or Project membership alone. The evolution matters: “not decided yet” was a deliberate state, not permission for the frontend or service layer to guess.

## What this chapter does not claim

This is an architecture and product evolution account. It does not claim that the original SIH proposal was fully delivered, that every v2 roadmap capability is complete, or that the current deployment has been independently exercised during this documentation review.

## Sources

- [SIH Problem Statement 1690 proposal](https://github.com/Mystify7777/aquaveda-v2) (historical project origin; original proposal supplied separately)
- [Product invariants](https://github.com/Mystify7777/aquaveda-v2/blob/106ad4e452f028bc1e2f9d61f7a73210e57bec10/docs/vision/product-invariants.md)
- [ADR-0002: Express backend boundary](https://github.com/Mystify7777/aquaveda-v2/blob/106ad4e452f028bc1e2f9d61f7a73210e57bec10/docs/adr/ADR-0002-backend-architecture.md)
- [ADR-0007 remediation grants](https://github.com/Mystify7777/aquaveda-v2/blob/106ad4e452f028bc1e2f9d61f7a73210e57bec10/docs/adr/ADR-0007-remediation-authorization.md)
- [Decision register](https://github.com/Mystify7777/aquaveda-v2/blob/106ad4e452f028bc1e2f9d61f7a73210e57bec10/docs/architecture/decision-register.md)
