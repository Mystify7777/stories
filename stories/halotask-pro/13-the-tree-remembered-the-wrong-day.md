# Chapter 13: The Tree Remembered the Wrong Day

The Growth Tree could award the correct amount of XP and still tell the wrong story about a user's consistency.

The bug appeared in an ordinary offline-first sequence. A person completed tasks on Monday and Tuesday without a connection, then the browser delivered both mutations after reconnecting on Wednesday. XP was correct: each new task ID earned its award. But the server recorded both awards under Wednesday, the day it received them. The tree saw one active day and a streak of one, even though the user had worked on three consecutive days.

The problem was not the arithmetic of the streak. It was the timestamp chosen as evidence for the day.

## Separate the time of the act from the time of delivery

The completion event already carried completedAt, a client-observed instant that the server validated. The correction introduced awardDayFor(completedAt, now). It uses the event's UTC calendar day when that day falls between today and seven days before today. If there is no accepted event, the event is in the future, or it is older than the seven-day window, the award belongs to the server's current UTC day.

This seven-day window is intentionally narrower than the 90-day completion-history window. History has a preservation job: retain an old completion accurately. Growth progression has a trust job: prevent a client-controlled timestamp from claiming an arbitrarily old streak day. The same event can remain a valid historical record while counting as today's award for the Growth Tree.

The selected day is threaded through the atomic award operation, including its capacity checks and legacy adoption reservation. The award ledger remains idempotent by task ID. Replaying or re-completing a task that was already awarded does not add XP or another active day. The change did not introduce a daily XP cap or change the +10 XP rule.

## Why this was a product bug

The Growth Tree is meant to reward consistency, not merely successful synchronization. Using server receipt time made the offline user look less consistent than the user who happened to stay online. The UI could not repair this by guessing from local state: the server remains authoritative for XP and progression, and a client preview is not durable truth.

The fix therefore uses a server-validated event timestamp, but only within a bounded window. It preserves the server's authority while allowing the event to carry the day the user actually acted.

The project log records focused tests for Monday, Tuesday, and Wednesday completions delivered on Wednesday, along with clock-skew, future-event, old-event, retry, and boundary cases. The local server suite passed without MongoDB-dependent suites, and the new real-MongoDB cases were added but could not be executed in the sandbox because MongoDB could not be downloaded. That distinction matters: deterministic rule coverage and live database concurrency coverage are different kinds of evidence.

### Evidence trail

- [Issue #24, G1: award day follows the completion event](https://github.com/Mystify7777/Halotask-Pro/issues/24)
- [Award-day implementation](https://github.com/Mystify7777/Halotask-Pro/tree/c1bd66ee1e5614d5b96b0539d8bfb6ce41340888/halotasks-server/src/utils/treeRules.ts)
- [Atomic award integration](https://github.com/Mystify7777/Halotask-Pro/tree/c1bd66ee1e5614d5b96b0539d8bfb6ce41340888/halotasks-server/src/utils/treeAward.ts)
- [Rule and concurrency tests](https://github.com/Mystify7777/Halotask-Pro/tree/c1bd66ee1e5614d5b96b0539d8bfb6ce41340888/halotasks-server/tests/treeAward.test.ts)
- [Recorded implementation and verification limits](https://github.com/Mystify7777/Halotask-Pro/blob/c1bd66ee1e5614d5b96b0539d8bfb6ce41340888/docs/logs.md)

### The boundary

A timestamp from a client is not automatically trustworthy because it is attached to an authenticated request. Here it is accepted as evidence only after validation and only for a limited progression window. That is a narrow compromise between offline usability and server authority.
