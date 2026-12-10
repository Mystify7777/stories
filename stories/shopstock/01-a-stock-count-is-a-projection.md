# Chapter 1: A Stock Count Is a Projection

An inventory application appears to need one number: how many units are on the shelf? The trouble begins when that number is treated as the history of how the shop got there.

ShopStock separates two things that are easy to collapse. A **StockEvent** records an operation that happened. **Product.quantity** is a materialized projection used for fast reads in product lists, dashboards, and low-stock checks. The event stream is authoritative; the quantity field is a convenience that can be recomputed.

That distinction was established before the domain implementation. The Phase 0.5 architecture-correction pass removed sync status from domain events, formalized quantity as a projection, and clarified that a mismatch must be resolved in favor of event history. The [progress log](https://github.com/Mystify7777/shopstock/blob/6b271e1f40016d42eaa7e208b5c076e4a040f1c7/docs/PROGRESS.md) records those corrections as foundational decisions, not later polish.

## Preserve what was requested, calculate what was applied

The revealing edge case is removing more stock than is currently available.

Suppose the register shows five units and the user confirms removal of eight. The product's visible quantity must not become negative. But changing the event to say that only five were requested would falsify the user's action.

ShopStock keeps the requested event immutable and clamps the materialized quantity at zero. The domain calculation also returns **appliedQuantity**: the amount that actually changed inventory. For an ADD, requested and applied quantities are the same. For a REMOVE, applied quantity is the smaller of the requested amount and the available amount.

That extra value matters when the user reverses the operation. An early architecture explanation proposed restoring the full requested amount. Review caught that this would manufacture inventory: removing eight from five leaves zero, and adding eight back would produce eight units even though only five ever existed. Reversal must restore the amount actually applied, not the amount requested.

This is a useful example of a domain model correcting its own documentation before the shortcut becomes a permanent rule.

## Why transport state stays elsewhere

A stock event is historical domain truth. Whether the server has received it is a separate transport concern. ShopStock therefore keeps pending/failed state in **SyncQueueEntry**, not on **StockEvent**.

If an event were mutated after creation to add a sync flag, the event would no longer be an immutable record of the operation. It would also couple history semantics to the current transport implementation. The queue can change state; the event remains what it was.

The same separation applies to product-change history. Metadata changes are represented by ProductChangeEvent records, while delivery state remains in the sync queue.

## The projection is useful precisely because it is not authoritative

Replaying every stock event for every list render would be wasteful. The product row therefore stores a current quantity for efficient reads. But because it is derived, it must never become a second independent source of truth.

This is not a generic event-sourcing platform. It is a focused domain rule: stock movement history owns inventory meaning; the current quantity is a projection maintained for usability and performance.

## Evidence trail

- [Architecture: domain model and quantity projection](https://github.com/Mystify7777/shopstock/blob/6b271e1f40016d42eaa7e208b5c076e4a040f1c7/docs/ARCHITECTURE.md)
- [Progress log: Phase 0.5 architecture corrections](https://github.com/Mystify7777/shopstock/blob/6b271e1f40016d42eaa7e208b5c076e4a040f1c7/docs/PROGRESS.md)
- [Stock event repository history and atomicity tests](https://github.com/Mystify7777/shopstock/commit/f686f21614f86598965689d2f5e6cd6737ecd0e9)
- [Product detail and stock operations milestone](https://github.com/Mystify7777/shopstock/commit/b4aa6c77763016e03b8eba4077c56d3bb20b6121)

## What this does not prove

The architecture and tests establish the intended local domain contract. They do not prove that every future inbound-sync path correctly recomputes projections after remote events arrive. The inbound reconciliation path remains an explicit investigation item in [#39](https://github.com/Mystify7777/shopstock/issues/39).
