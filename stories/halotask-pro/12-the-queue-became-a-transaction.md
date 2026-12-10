# Chapter 12: The Queue Became a Transaction

The first offline queue was a list of requests waiting for a network. That is a useful starting point, but it leaves a dangerous gap: the interface can change before the user's intent is safely recorded. If the browser closes between those events, the screen showed a mutation that the durable queue never received.

Issue #57 changed the order of operations. A task mutation now validates locally, reads the current task list and queue, derives the new state, and writes both the task list and queue entries in one IndexedDB transaction. The UI renders only after that transaction commits. Online and offline mutations use the same local-first path; the network drain happens afterward. A fresh server list also cannot erase a task that still has queued work, and a stale server answer is not adopted over a newer local state.

This changed what “saved” means. A task can be saved on the device before it is synchronized with the server. Those are separate states, and the interface must not confuse them.

## Make synchronization observable

Issue #58 stopped letting individual code paths announce that synchronization had succeeded. A pure state function derives status from facts: online state, durable queue length, whether a drain is running, why the last drain stopped, explicit server refusals, and the last confirmed time.

The resulting states distinguish offline work, pending work, active synchronization, an unreachable server, an authentication block, an explicit rejection, and a confirmed empty queue. A successful confirmation advances only when a drain or list fetch actually observes the queue empty. Opening the application, changing a task locally, or merely reading the queue does not count as a successful sync. There is no automatic retry loop hidden behind the status line; retry remains explicit and follows the existing triggers.

## Coalescing is a contract

The queue had already been compacting common offline sequences. Issue #59 made those rules explicit and tested them as a contract. An edit queued after a delete is dropped rather than sent to a task that no longer exists. An ordinary edit may merge across a completion only if it cannot overwrite completion fields. Completion entries themselves remain separate events: complete, uncomplete, complete cannot collapse into one final boolean.

The queue's unit is therefore not every click. It is the minimum ordered set of operations needed to preserve the user's intent. Coalescing is safe only where the operations' meanings compose.

## Batching does not mean atomicity

Issue #60 moved replay to a batch endpoint. A request can carry up to 50 mutations, with a 1 MB body limit and a per-user request limit. Each mutation has its own mutationId and receives an individual outcome: applied, replayed, rejected, failed, or skipped. The batch is deliberately not atomic. A transient failure blocks later operations for the same task, but unrelated tasks can continue.

Idempotency is bounded and attached to the write it protects. Creates use a clientKey and a partial unique index. Ordinary updates use a per-task appliedMutations marker written in the same conditional update, with a bounded window of 25. Completion transitions use completionId. A changed payload that reuses an update mutation ID is rejected. The old single-create fallback remains non-idempotent, which is why fallback behavior is a compatibility path rather than an equivalent guarantee.

Issue #62 introduced explicit base-state conflict evaluation for offline edits. The server compares the fields the client edited against the base it observed, applies the update conditionally, and distinguishes a real field conflict from a same-value request. It does not claim to establish a global order across devices: ordinary task updates retain server-arrival-order last-write-wins semantics unless the base check detects a conflict.

## The acknowledgement race

The most revealing bug arrived after batching. Issue #61 exposed three related races. First, the client checked whether a server answer was stale outside the lock and adopted it later. An edit could commit in between, then be overwritten by the older server copy and appear synced while its mutation was still queued. Second, a list response that began before an acknowledgement could arrive afterward and restore older data. Third, pendingSync was being set by the adoption path rather than derived from the durable queue, so a task could claim it was synced while a completion remained queued.

The correction moved the decision into one IndexedDB transaction. The client reads the task list and queue together, decides whether the response is stale from the queue visible in that transaction, applies a synchronous adoption, and writes the result. Every synchronization-induced write derives pendingSync from the queue in that same transaction. A client-only syncedRevision tracks the updatedAt of the last adopted server representation; strictly older snapshots are refused.

That revision is an ordering signal, not a globally unique version. The change fixes the identified client-side races, but does not turn updatedAt into a distributed version vector or make the server a multi-writer merge engine.

## What the queue still does not promise

The batch endpoint is not a transaction across all mutations. Server-arrival-order last-write-wins remains for operations without a detected base conflict. The project log explicitly records that no cross-device operation ordering is established. Cross-tab task-list refresh is also not the same as queue-count notification. Some real-MongoDB concurrency suites were added because in-memory doubles cannot establish unique-index and conditional-write behavior; local environments that cannot start MongoDB cannot claim those suites passed.

### Evidence trail

- [Issue #57: local-first task mutations](https://github.com/Mystify7777/Halotask-Pro/issues/57)
- [Issue #58: explicit sync state](https://github.com/Mystify7777/Halotask-Pro/issues/58)
- [Issue #59: queue contract](https://github.com/Mystify7777/Halotask-Pro/issues/59)
- [Issue #60: batched task synchronization](https://github.com/Mystify7777/Halotask-Pro/issues/60)
- [Issue #61: acknowledgement races](https://github.com/Mystify7777/Halotask-Pro/issues/61)
- [Issue #62: task conflict resolution](https://github.com/Mystify7777/Halotask-Pro/issues/62)
- [Queue and reconciliation implementation](https://github.com/Mystify7777/Halotask-Pro/tree/0fc6b4320424e367a07a5b670dada803f9f4b100/halotasks-client/src/offline)
- [Batch sync and mutation services](https://github.com/Mystify7777/Halotask-Pro/tree/0fc6b4320424e367a07a5b670dada803f9f4b100/halotasks-server/src/services)
- [Issue #61 reproduction and correction](https://github.com/Mystify7777/Halotask-Pro/blob/0fc6b4320424e367a07a5b670dada803f9f4b100/docs/logs.md)

### The lesson

An offline queue is not just a retry list. It is durable application state. Its relationship to the local task list must be atomic, its replay semantics explicit, and its acknowledgement state derived from what is actually still queued. Otherwise the interface can be internally consistent while lying about whether the user's work survived.
