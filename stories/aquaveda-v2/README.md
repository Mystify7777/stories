# AquaVeda v2: Building a Civic Water Platform Without Guessing

**Story status:** Evidence-backed engineering book  
**Source repository:** [Mystify7777/aquaveda-v2](https://github.com/Mystify7777/aquaveda-v2)  
**Reviewed source revision:** [106ad4e452f028bc1e2f9d61f7a73210e57bec10](https://github.com/Mystify7777/aquaveda-v2/commit/106ad4e452f028bc1e2f9d61f7a73210e57bec10)  
**Review date:** 2026-12-10

AquaVeda is substantial enough to deserve a project book rather than a handful of unconnected incident reports. This book follows the product and its engineering decisions from the SIH 2024 proposal through the current v2 architecture, discovery system, governance protocol, and Knowledge authoring evolution.

The chapters distinguish four kinds of evidence:

- **Implemented:** source and merged changes establish that the behavior exists.
- **Accepted design:** an accepted ADR defines the contract, but implementation may still be pending.
- **Operational constraint:** a deployment, migration, or verification requirement limits what can safely be claimed or run.
- **Historical proposal:** a roadmap or design discussion records intent, not shipped behavior.

The reviewed source revision is pinned so that later changes do not silently rewrite the evidence behind these chapters. The review did not execute the source test suites or production migrations. Historical CI and verification results are attributed to their recorded runs; they are not presented as fresh executions from this documentation pass.

## Contents

1. [From SIH proposal to deliberate rebuild](01-from-sih-to-deliberate-rebuild.md)
2. [Discovery metadata is a publication invariant](02-discovery-metadata-and-legacy-remediation.md)
3. [Measure the query before buying a search engine](03-knowledge-discovery-benchmark.md)
4. [Making governance audit events survive crashes](04-durable-governance-audit-outbox.md)
5. [Immutable Knowledge revisions without a transaction](05-immutable-knowledge-revisions-and-migration.md)
6. [Inline images: a security contract before an upload button](06-private-inline-image-contract.md)
7. [Finding remediation recipients without leaking governance state](07-identity-lookup-and-grant-boundaries.md)

## Focused incident stories already in the archive

These earlier entries remain separate, focused stories. They are linked here rather than copied into the book:

- [#145: Browser authentication failed at the cross-origin boundary](../aquaveda-cross-origin-auth-boundary.md)
- [#151: A correct try/catch still made the test fail](../aquaveda-landing-test-boundary.md)
- [#152: Wake-up UX and React timer synchronization](../aquaveda-wake-up-test-synchronization.md)
- [#157: The DOM was ready before the test observer](../aquaveda-157-observer-race.md)
- [#186: CI found the bug in the test, not the Community feature](../aquaveda-community-activity-ci-boundary.md)
- [#224: Account restoration could delete a fresh session](../aquaveda-restoration-session-race.md)

The cross-project [cold-start handling comparison](../cold-start-handling-comparison.md) also includes AquaVeda, but is intentionally kept as a comparative reference rather than duplicated here.

## Reading the project honestly

AquaVeda's SIH proposal described a broad platform vision: water-conservation knowledge, expert contributions, community discussion, collaborative projects, maps, recommendations, and eventual real-time information. That proposal is historical product intent, not evidence that every proposed capability shipped.

The v2 implementation is a deliberate rebuild. It preserves useful domain intent while replacing legacy implementation choices. The project also keeps architecture extensible without turning the present product into a generic environmental platform.

The most useful recurring pattern across the book is restraint: do not invent authority, metadata, history, delivery guarantees, or production capabilities that the system cannot actually prove.

## Candidates intentionally not promoted to stories yet

- **#291 — absolute session expiry and automatic refresh:** merged on December 6, but the full implementation and failure-path history were not audited deeply enough in this pass to write a defensible chapter.
- **#305 — reproducible Docker Compose development stack:** still open at review time. Its local MongoDB replica-set topology, local HTTPS, and production-deployment isolation may warrant a story after merge and source review.
- **#294 — Admin directory boundary and session-refresh coordination patch:** excluded because the reviewed patch was not established as merged source history. Its findings should be revisited against the final merged implementation, if/when it lands.
