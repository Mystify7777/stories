# Chapter 2: A Retry Must Not Move Stock Twice

Offline applications cannot assume that a request and its response travel together. A device may send a stock operation, the server may commit it, and the response may disappear before the device receives it. The client then has to retry without knowing whether the first attempt succeeded.

For stock, a duplicate request is not harmless. Applying the same ADD twice changes inventory.

ShopStock addresses this at the backend boundary with client-generated event identity and transactional persistence. For insert-only stock events, the event ID is also the client ID and server record identity. A retry reuses that identity. If the event already exists for the owning account, the server returns the persisted event and does not apply the quantity mutation again.

The ordering of checks is important: the idempotency lookup happens before quantity-consistency validation. A legitimate retry may carry an old expected quantity because the first request already changed the stored product. If the server checked quantity first, it could reject a retry of an operation it had already accepted. Event identity must be checked first.

Duplicate-event idempotency and quantity consistency solve different problems. Idempotency applies when the same event ID is submitted again: the server returns the already-persisted event and performs no second mutation, regardless of how stale the retry's expected quantity has become. Quantity consistency applies only when the event ID is new and the server must decide whether the requested stock movement is safe to commit.

## Stale quantities are not all conflicts

A stale **expectedCurrentQuantity** does not automatically reject a new event. ADD events are accepted and applied in full even when the client's expected quantity is stale. A normal REMOVE (one whose requested quantity does not exceed the quantity the client confirmed) is accepted when the server currently has enough stock to remove that amount; the server does not require an exact quantity match.

Over-removal is different. If the client requested more than the quantity it confirmed, the server accepts that REMOVE only when its current quantity still exactly equals the client's confirmed quantity. That preserves the same clamped **appliedQuantity** the client observed. If the server quantity has changed in either direction, the request returns **QUANTITY_CONSISTENCY_CONFLICT** rather than applying a different amount. A REMOVE reversal is stricter still: it must fit the current server quantity and is never clamped. Reversal identity, direction, original applied quantity, and already-reversed checks are validated separately before the quantity rule.

## One transaction, several invariants

A stock mutation coordinates more than one document. The backend transaction performs the idempotency lookup, verifies product ownership, validates reversal rules, applies the REMOVE-specific quantity-consistency rule, calculates applied quantity, inserts the event, updates the product projection, and updates the original event's reversal marker when needed.

The transaction matters because a partial result would be dangerous. An event without its quantity projection update would make history and visible stock disagree. A quantity update without its event would make the change unauditable. A reversal marker without the reversal event would leave an incomplete history.

The service also checks that conditional updates actually matched a record instead of silently treating a zero-match write as success.

## A reversal is another event, not deletion

ShopStock does not delete a stock event to undo it. A reversal is represented by another event that references the original through **reversalOf**. The server verifies ownership, product identity, opposite event type, and that the original event has not already been reversed.

The server uses the original event's persisted **appliedQuantity** as the quantity basis. It does not trust the client to invent a reversal amount. This preserves the distinction between what the user asked to remove and what inventory could actually be changed.

## The transaction is also a product boundary

The backend Product endpoint does not own arbitrary quantity mutation. Quantity changes belong to the StockEvent transaction. Product persistence handles product state; stock persistence handles stock movement.

That division prevents a generic metadata update from becoming an alternate route for changing inventory without history. It also gives synchronization a clear contract: metadata writes and stock writes are different operations with different invariants.

## Evidence trail

- [Architecture: StockEvent and reversal model](https://github.com/Mystify7777/shopstock/blob/6b271e1f40016d42eaa7e208b5c076e4a040f1c7/docs/ARCHITECTURE.md)
- [Phase 5 progress and backend contract](https://github.com/Mystify7777/shopstock/blob/6b271e1f40016d42eaa7e208b5c076e4a040f1c7/docs/PROGRESS.md)
- [Phase 5D/5E backend implementation: idempotency-first quantity mutation and reversal validation](https://github.com/Mystify7777/shopstock/commit/c7ecc26f31dbe3cb04e75c9abf780975d97410ba)
- [Backend Phase 5 implementation history](https://github.com/Mystify7777/shopstock/commits/master)
- [Executable quantity-rule regression tests](https://github.com/Mystify7777/shopstock/blob/master/backend/tests/stockEventRule.test.js)
- [Idempotency-first retry and stale-ADD route tests](https://github.com/Mystify7777/shopstock/blob/master/backend/tests/stockEventRoutes.test.js)

## What remains difficult

Idempotent upload does not solve every synchronization problem. A quantity-consistency conflict can still occur when another operation has changed the product. The client needs a deliberate conflict/reconciliation policy; retrying blindly is not necessarily safe. That is one reason later sync work was required to begin with investigation rather than an assumed retry algorithm.
