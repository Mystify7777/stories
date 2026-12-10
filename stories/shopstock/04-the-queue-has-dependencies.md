# Chapter 4: The Queue Has Dependencies

An offline-first application is not made reliable by putting failed HTTP requests into an array. It needs to preserve local intent, respect dependencies between operations, and know when an operation is safe to retry.

ShopStock stores domain records locally and queues the work required to send them to the backend. The queue is transport state. It is not the stock history itself. A stock event remains an immutable record whether it is pending, uploaded, or failed.

That separation was a deliberate architecture correction: sync status was removed from StockEvent and ProductChangeEvent, and queue entries became the only place where delivery lifecycle is represented.

## Ordering is part of correctness

Some queued operations depend on earlier operations. A stock event for a newly created product cannot be accepted remotely before the product exists. If the product-create entry fails, dependent entries must remain pending rather than being sent against a missing remote record.

The December synchronization work added lifecycle handling to hold back entries that depend on a failed product create. It also made stock-event queue payloads carry only the product ID and quantity, and product updates carry only changed fields. That reduces the chance that stale local snapshots leak into later requests.

A separate local settings change added a signed-out guard: default classifications seeded on a device must not be drained without credentials and then incorrectly marked as failed. This is a subtle case where locally valid data is not necessarily remotely owned or ready to synchronize.

## Triggering a drain is not the same as handling its failure

The project later audited when the queue is drained. A mutation may be saved locally while online, but if the queue only drains at startup, connectivity restoration, or login, the server may not receive it promptly. Issue [#41](https://github.com/Mystify7777/shopstock/issues/41) tracks prompt draining after local mutations.

Issue [#42](https://github.com/Mystify7777/shopstock/issues/42) captures a different boundary: the drainer intentionally propagates unexpected programming errors, but fire-and-forget application triggers need a deliberate rejection/reporting path. Replacing the promise with **void** does not handle a rejection. The desired fix is not to swallow all exceptions inside the drainer; it is to handle unexpected failures at the application-owned trigger boundary.

Permanent API failures create another unresolved problem. Automatically retrying every failure can repeat invalid work forever, while deleting a failed entry can destroy user intent or break dependent operations. Issue [#40](https://github.com/Mystify7777/shopstock/issues/40) calls for an explicit recovery policy that preserves operation identity and payload evidence.

## The missing half: inbound synchronization

The most important limitation is that outbound success is not multi-device convergence. The repository audit found a primarily local-to-server path and did not identify a complete frontend pull-and-merge path that updates IndexedDB from remote changes.

That means a new device can lack inventory that already exists on another device, and clearing browser storage can leave the user unable to recover the account's inventory through the app. Issue [#39](https://github.com/Mystify7777/shopstock/issues/39) records this as a high-priority product capability and requires an explicit contract for cursors, partial pulls, duplicate delivery, interrupted pulls, and concurrent local writes.

The right claim is narrow: ShopStock has outbound queued synchronization and tests for remote persistence. Full multi-device convergence is not established.

## Evidence trail

- [Architecture: events versus sync state](https://github.com/Mystify7777/shopstock/blob/6b271e1f40016d42eaa7e208b5c076e4a040f1c7/docs/ARCHITECTURE.md)
- [Sparse payload and two-device test milestone](https://github.com/Mystify7777/shopstock/commit/cf185edbe4361b929cbbe2bed473b910106b6819)
- [Default classification seeding and signed-out drain guard](https://github.com/Mystify7777/shopstock/commit/b1ea14bfc9d9b70592a6c9cf0afd37315d615e8e)
- [Prompt-drain trigger commit](https://github.com/Mystify7777/shopstock/commit/ba87203e43a0f2d032555801871ba465b814433f)
- [Issue #39: inbound sync and convergence](https://github.com/Mystify7777/shopstock/issues/39)
- [Issue #40: failed-entry recovery](https://github.com/Mystify7777/shopstock/issues/40)
