# Immutable Knowledge revisions without a transaction

**Evidence type:** Accepted architecture and merged persistence/migration milestone  
**Issue:** [#290](https://github.com/Mystify7777/aquaveda-v2/issues/290)  
**Architecture:** [ADR-0016](https://github.com/Mystify7777/aquaveda-v2/blob/106ad4e452f028bc1e2f9d61f7a73210e57bec10/docs/adr/ADR-0016-knowledge-revision-lifecycle.md)  
**Persistence milestone:** [PR #307](https://github.com/Mystify7777/aquaveda-v2/pull/307), merged 2026-12-07

## One mutable article could not represent two truths

The original Knowledge lifecycle treated one mutable document as the article and its current submission. That model could not safely represent an approved public article while its author edited a new draft or waited for review.

Changing the same document to `pending_review` could remove the last approved version from public discovery. Updating its body could expose unreviewed content. The product needed stable article identity, a published version, an editable working copy, and an immutable submitted snapshot.

## A hybrid persistence model

ADR-0016 keeps the existing Knowledge document as the stable article aggregate and public projection:

- top-level fields continue to represent the currently published content;
- an embedded `workingRevision` stores editable content with an `editVersion`;
- `publishedRevisionId`, `pendingRevisionId`, and `latestRejectedRevisionId` point to immutable snapshots;
- a dedicated `KnowledgeRevision` collection stores submitted content;
- review decisions remain embedded in `Knowledge.reviewHistory`, with new decisions pinned to a revision ID and number.

This preserves the existing public DTO and query shape. An approved article remains publicly approved while an unpublished working or pending revision exists.

The design is intentionally not “put every revision in a new collection and rewrite all reads.” The stable top-level publication projection avoids making public reads depend on joining private workflow state.

## Concurrency and idempotency are part of the model

Working saves use optimistic concurrency through the expected revision number and edit version. A stale edit loses with a state-race result.

Submission uses a durable short-lived lease and a client-generated UUID idempotency key that survives reloads and retries. The maximum lease is 15 minutes. A retry may reuse a snapshot only when the complete immutable content and provenance match exactly; duplicate-key handling is not blind reuse.

A request that encounters an existing snapshot does not own it and must never delete it as compensation. If snapshot insertion succeeds but the parent pointer update fails, the snapshot remains an orphan for deferred collection. It is not public and cannot enter the review queue without a parent pointer.

## Cleanup has a race of its own

The orphan collector cannot atomically check references in Knowledge and delete a snapshot in another collection. The design therefore requires an ordering invariant:

- the collector waits 24 hours after lease expiry, plus a 5-minute clock-skew allowance;
- it checks all parent references by exact snapshot ID and rechecks immediately before deletion;
- a grace-expired orphan cannot be reused by a new submission;
- cleanup is bounded, hourly, and observable.

This is a good example of a constraint shaping the protocol rather than being waved away with “we'll add a transaction.”

## Legacy migration preserves what is known

PR #307 adds an additive, dry-run-first, resumable migration. It backs up both the source Knowledge collection and destination KnowledgeRevision collection using checksummed Extended JSON, validates provenance and content, creates/reuses version-one snapshots, and conditionally attaches parent pointers.

Drafts become embedded working copies. Pending, approved, and rejected records receive immutable version-one snapshots. Existing body, status, metadata, review history, and public root fields are preserved. Legacy `submittedAt` is not fabricated when the old system never recorded it; `updatedAt` is retained as `legacySourceUpdatedAt`.

Production migration is a separate operator operation. The runbook requires an independent verified backup, dry-run with zero conflicts, a maintenance window, paused Knowledge writes while public reads remain available, and post-migration verification. The merged PR did not itself execute the production migration.

## Verification boundary

PR #307 records nine real-Mongo migration tests covering dry-run and apply guards, legacy statuses, backup manifest, orphan reuse, conflicts, unknown states, idempotent reruns, preflight/apply drift, and history preservation. The PR description states that production migration must not be run as part of that change.

This documentation pass did not run tests or execute any migration. It records the merged implementation and the operator constraints without claiming production data has been migrated.

## Sources

- [ADR-0016](https://github.com/Mystify7777/aquaveda-v2/blob/106ad4e452f028bc1e2f9d61f7a73210e57bec10/docs/adr/ADR-0016-knowledge-revision-lifecycle.md)
- [PR #300: proposed revision lifecycle](https://github.com/Mystify7777/aquaveda-v2/pull/300)
- [PR #303: ADR acceptance](https://github.com/Mystify7777/aquaveda-v2/pull/303)
- [PR #307: persistence and migration](https://github.com/Mystify7777/aquaveda-v2/pull/307)
- [Knowledge revision migration runbook](https://github.com/Mystify7777/aquaveda-v2/blob/106ad4e452f028bc1e2f9d61f7a73210e57bec10/docs/ops/knowledge-revision-migration.md)
