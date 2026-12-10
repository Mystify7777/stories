# Chapter 11: A Completion Is an Event

A completed checkbox looks like a boolean. In an offline-first system with multiple devices, history, and rewards, it is a historical fact: someone completed a particular task at a particular time, and may later revoke that completion. Treating the fact only as a field on the current task proved too weak for the history HaloTask Pro wanted to preserve.

The earlier model stored one DayHistory snapshot per user and local day. The client pulled a snapshot, merged task IDs with its local copy, then sent the merged replacement back. This made offline history possible, but the server's upsert replaced the day's snapshot; it did not merge two devices' writes inside MongoDB. Two devices could read the same old snapshot, independently merge different completions, and overwrite one another. The project documented that limitation rather than pretending client reconciliation was server-side conflict resolution.

## Preserve the transition, not just the current value

Issue #47 introduced CompletionRecord as a durable record of each completion transition. A record has its own completionId, taskId, completedAt, utcOffsetMinutes, localDate, and snapshots of the task title and estimated duration. The server stores receivedAt separately from completedAt. The time the server receives an offline event is not the time the user completed the task.

Uncompletion revokes the exact completion record. It does not erase history or revoke whichever record happens to be associated with a task later. A task carries the completionId for the completion it currently represents. A partial unique index permits only one active completion record for a task; a losing concurrent record is retained as superseded. The server validates event identity, ownership, timestamp range, and local-date derivation.

The first design still needed a stronger ordering rule. A complete request and an uncomplete request from separate devices could arrive in the opposite order from the user's actions. The server moved completion arbitration to the task write: the task's completed state and completionId are changed conditionally, the matching record is written, the request checks that the task still holds that completion, and only then may the Growth Tree award run. A stale request cannot simply revoke a newer completion. The documented invariant became precise: a completed task must have exactly one active live record matching its completionId.

This is not full event sourcing. The task remains the current-state record, while CompletionRecord preserves completion transitions for history and reconciliation. The event is the durable historical fact; the task is still the current task.

## Migration without inventing the past

Migration from DayHistory was deliberately conservative. It writes deterministic migrated records from existing snapshots, but does not invent a completion timestamp or reconstruct events from the current Task or Growth Tree documents. A migrated record can have an unknown completedAt and offset while preserving the day and task membership the old snapshot actually recorded.

Migration runs per day in a MongoDB transaction. It skips days still writable by legacy clients, skips a whole day if one entry cannot be represented, and refuses to apply without a replica set or mongos. The dry-run-first CLI makes the boundary explicit. A day with any existing CompletionRecord is treated as canonical, which created another edge case: a day could contain one new canonical completion and several older legacy completions. Phase 2F repaired mixed days per task, using the same deterministic IDs as a pure migration and re-reading the day inside the transaction. A revoked canonical record still covers its task and day; migration does not resurrect it.

## Delivery is not acknowledgement

The client learned the canonical contract in stages. It reads canonical days from the server and treats them as authoritative, while retaining local completions that have not appeared in the canonical answer as unreconciled. A canonical answer can acknowledge a completion, but merely sending or queueing an event cannot. The client remembers canonical days and suppresses legacy snapshot writes for them, including a pre-send re-check that closes a cross-tab race.

Phase 2E connected the real completion controls to that server contract. Completing or reopening a task creates one event at the moment of transition. Online, the event travels with the task write. Offline, it is stored as a distinct completion entry in the existing queue. Completion entries are not coalesced with ordinary updates: complete, revoke, complete must remain three events. A task deleted before delivery does not erase the completion; the processor can send the event to the standalone endpoint. That orphan-history endpoint records history but does not award Growth Tree XP.

A failed online request queues the same event ID that was sent. If the server committed but the response was lost, retrying the same ID is safe. The client asks history to reconcile after delivery, but waits for the canonical history answer before treating the completion as acknowledged.

## The cost of preserving facts

The design adds more state and more lifecycle rules than a daily snapshot. It also has bounded timestamp semantics: completion history accepts events up to 90 days back and five minutes ahead, while Growth Tree progression later uses a much narrower seven-day award-day window. History can preserve an older event without granting it an older streak day.

The migration and event pipeline were tested with deterministic race, retry, and failure cases. Real-MongoDB suites were added for transaction and index properties, but the project logs distinguish tests that ran locally from suites only typechecked because the environment could not download MongoDB. This book does not turn those test files into a claim of production certification.

### Evidence trail

- [Issue #47](https://github.com/Mystify7777/Halotask-Pro/issues/47)
- [CompletionRecord model](https://github.com/Mystify7777/Halotask-Pro/blob/0fc6b4320424e367a07a5b670dada803f9f4b100/halotasks-server/src/models/CompletionRecord.model.ts) · [Record service](https://github.com/Mystify7777/Halotask-Pro/blob/0fc6b4320424e367a07a5b670dada803f9f4b100/halotasks-server/src/utils/completionRecords.ts)
- [Completion transition arbitration](https://github.com/Mystify7777/Halotask-Pro/tree/0fc6b4320424e367a07a5b670dada803f9f4b100/halotasks-server/src/utils/taskCompletion.ts)
- [Completion migration](https://github.com/Mystify7777/Halotask-Pro/tree/adfc49ab67c897697a57c261e0cbee1aed0f8f5d/halotasks-server/src/utils/completionMigration.ts)
- [Client completion event pipeline](https://github.com/Mystify7777/Halotask-Pro/tree/0cb68833eb4e2995c6042744a77b9b28823d4270/halotasks-client/src/offline/completionEvents.ts)
- [Client pipeline tests](https://github.com/Mystify7777/Halotask-Pro/tree/0cb68833eb4e2995c6042744a77b9b28823d4270/halotasks-client/src/offline/completionPipeline.test.ts)
- [Canonical-day recovery boundary](https://github.com/Mystify7777/Halotask-Pro/commit/5730476a93e2984f42df6d22640f4c295dcdf186)
- [Mixed-day migration repair](https://github.com/Mystify7777/Halotask-Pro/commit/adfc49ab67c897697a57c261e0cbee1aed0f8f5d)
- [Development log](https://github.com/Mystify7777/Halotask-Pro/blob/0fc6b4320424e367a07a5b670dada803f9f4b100/docs/logs.md)

### What remains limited

The legacy DayHistory endpoint and snapshot model remain for compatibility; this was a staged migration, not an instant deletion. Orphaned completion events preserve history but do not earn XP. Real-MongoDB suites exist for transaction and concurrency properties, but a test's existence is not evidence that every deployment environment has executed it.
