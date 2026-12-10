# Making governance audit events survive crashes

**Evidence type:** Accepted and implemented durability protocol  
**Issue:** [#204](https://github.com/Mystify7777/aquaveda-v2/issues/204)  
**ADR:** [ADR-0014](https://github.com/Mystify7777/aquaveda-v2/blob/106ad4e452f028bc1e2f9d61f7a73210e57bec10/docs/adr/ADR-0014-durable-governance-audit-consistency.md)  
**Accepted:** 2026-12-04

## The original consistency gap

An account-governance operation changed the User document with a conditional atomic write, then inserted a GovernanceEvent into a separate collection. A crash or database failure between those writes could leave the account in its new state with no corresponding audit event.

The previous implementation also retried event persistence and eventually returned an error even though the state transition had already committed. That response was misleading: the caller saw failure after the operation had succeeded.

The missing event could not safely be reconstructed from current account state. The original actor, private reason, safe reason, and event time were not all derivable later.

## Why a transaction was not the default answer

A transaction would make the two writes atomic, but MongoDB multi-document transactions require a replica set or sharded cluster. The repository's production topology was not verified to guarantee that prerequisite. Tests using a replica set did not prove that the supported deployment had one.

The ADR therefore chose a design that relies only on single-document atomicity, which MongoDB provides across supported topologies.

## The same-document outbox

The transition now stages its audit intent in `User.governanceOutbox` as part of the same conditional atomic update that changes account state and increments `accountStateVersion`.

The protocol has two explicit steps:

1. `stageTransitionEvent` validates the complete event input and produces the outbox fragment before the state write.
2. The conditional User update commits the new state, version, and outbox intent together.
3. `settleTransitionEvent` inserts the event idempotently, then removes the outbox intent.

A lost state race writes neither the transition nor its intent. A committed transition always has either the final event or a durable intent waiting for delivery.

The event sink is at-least-once, but the unique idempotency key makes delivery idempotent. If a process crashes after event insertion but before removing the outbox entry, recovery sees the same event and safely removes the intent without creating a duplicate.

## Failure semantics changed deliberately

If event delivery fails after the state transition commits, the operation still succeeds and returns `eventId: null`. The intent remains durable, the failure is logged, and recovery retries it.

A same-key/different-content collision is treated as poison: it is not retried, overwritten, or “fixed” by inventing an event. It remains flagged for operator investigation.

A recovery loop runs immediately at process startup and every 60 seconds. It is idempotent across API instances. Monitoring exposes pending and poison counts and the age of the oldest pending intent.

The private reason remains protected: it is selected out, stripped from JSON, excluded from DTOs, and removed from the outbox after delivery.

## The trade-off

This design avoids requiring transactions in an environment whose production transaction capability was not verified. In exchange, it introduces a durable outbox, an at-least-once delivery path, recovery work, monitoring, and a poison state that currently requires manual investigation.

The ADR explicitly says when to revisit the choice: once a transaction-capable production topology is verified and a second multi-document governance requirement justifies the operational dependency.

It also records a separate unresolved issue: Issue dispositions require transactions, and that production requirement was not yet documented or verified. The outbox decision does not magically solve unrelated transaction needs.

## Evidence

ADR-0014 records verification on both a single-node replica set and standalone `mongod`, plus deterministic crash boundaries and real child-process termination tests. The current project notes report 59 durability tests for that suite, including restart recovery, concurrency, expiry paths, privacy, and partial-index planning. Those are historical verification records, not fresh test runs from this documentation pass.

## Sources

- [ADR-0014](https://github.com/Mystify7777/aquaveda-v2/blob/106ad4e452f028bc1e2f9d61f7a73210e57bec10/docs/adr/ADR-0014-durable-governance-audit-consistency.md)
- [Governance audit recovery runbook](https://github.com/Mystify7777/aquaveda-v2/blob/106ad4e452f028bc1e2f9d61f7a73210e57bec10/docs/ops/governance-audit-recovery.md)
- [Governance audit service](https://github.com/Mystify7777/aquaveda-v2/blob/106ad4e452f028bc1e2f9d61f7a73210e57bec10/server/src/services/governance-audit.js)
- [Issue #288: platform-aware crash assertions](https://github.com/Mystify7777/aquaveda-v2/pull/288)
